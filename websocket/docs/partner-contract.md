# Kontrakt rozhraní s partnerskou aplikací

> Tento dokument musí být **shodný v dokumentaci obou projektů** (podle zadání z Moodlu). Vyplňte jej společně s druhou dvojicí před začátkem implementace.

## 1. Základní údaje o zapojení

- **Naše aplikace (Tři Schody):** WebSocket server pro tablety a obsluhu hospody.
- **Partnerská aplikace:** *(doplnit název a téma — např. Webhook systém / REST API)*
- **Směr komunikace:** *(vybrat, co platí)*
  - [ ] **Partner → My (Příchozí Webhook):** Partner posílá HTTP `POST` na náš endpoint, my událost zpracujeme a rozešleme přes WebSocket.
  - [ ] **My → Partner (Volání REST / Webhook):** My posíláme objednávky/události partnerovi přes HTTP.
  - [ ] **Obousměrně:** Kombinace obou.

## 2. Smluvené endpointy a URL

| Směr | Metoda & Cesta | Účel |
| :--- | :--- | :--- |
| Partner → My | `POST /api/webhooks/partner` *(návrh)* | Příjem události od partnerské aplikace |
| My → Partner | `POST /...` *(doplnit s partnerem)* | Registrace našeho odběru / odeslání dat partnerovi |

## 3. Formát payloadů (výměna dat)

### Příklad příchozího Webhooku (Partner → My)
```json
{
  "eventId": "evt-001",
  "event": "order.created",
  "timestamp": "2026-12-01T14:30:00Z",
  "data": {
    "tableId": 4,
    "items": [
      { "itemId": "beer-pilsner", "name": "Pilsner Urquell 0.5l", "qty": 2, "category": "bar" }
    ]
  }
}
```

> *Přesný seznam událostí (`event`), povinných polí a datových typů (např. ID položek, ID stolů, měna) doplňte po schůzce s druhou dvojicí.*

## 4. Bezpečnost a ověření zpráv

- **Autentizace / podpis:**
  - [ ] HMAC-SHA256 v hlavičce (např. `X-Webhook-Signature: sha256=<hex>`) + timestamp (`X-Webhook-Timestamp`)
  - [ ] API klíč v hlavičce (`X-API-Key`)
- **Sdílený tajný klíč (secret):** Předává se mimo git (v `.env`).
- **Ověření existence cílové adresy (handshake):** *(ano/ne + jak přesně má endpoint odpovědět, např. vrátit `challenge` token se statusem `200 OK`).*

## 5. Co se stane při nedostupnosti druhé strany

| Situace | Chování naší aplikace (WebSocket) | Chování partnerské aplikace |
| :--- | :--- | :--- |
| **Partner je nedostupný** (timeout / 5xx / connection refused) | Lokální objednávání na tabletech a displejích funguje dál; odchozí požadavky pro partnera se zařadí k opakování / označí jako `pending_sync` a obsluha vidí upozornění. | *(doplnit)* |
| **Naše aplikace je nedostupná** | Po naskočení se synchronizuje aktuální stav *(případně přes partnerův REST/historii)*. | Partner opakuje doručení webhooku s backoffem (např. 3–5 pokusů) a chybu zapíše do historie doručení. |
| **Neplatný payload / chybný podpis** | Vracíme HTTP `400 Bad Request` (neplatná data) nebo `401 Unauthorized` (neplatný podpis) v jednotném JSON formátu chyby. | Partner `4xx` chyby neopakuje (neprovádí retry) a zaloguje chybu kontraktu. |
| **Duplicitní doručení stejné události** | Kontrolujeme `eventId` (deduplikace) — již zpracovanou událost znovu nepropisujeme, ale vrátíme `200 OK`. | Může bezpečně provádět retry bez rizika zdvojení objednávky. |

## 6. Časové limity a kódy odpovědí

- **Timeout pro HTTP/Webhook volání:** např. `5 s`
- **Úspěšné přijetí webhooku:** `200 OK` nebo `202 Accepted`
- **Chybový formát:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Popis chyby srozumitelný pro člověka"
  }
}
```
