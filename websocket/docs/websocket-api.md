# Dokumentace WebSocket rozhraní — Tři Schody

> **Stav dokumentu:** Návrh (Draft) — finální detaily se doplní po domluvě kontraktu s partnerskou dvojicí a volbě tech stacku.

## 1. Připojení a autentizace

- **URL:** `ws://<host>:<port>/ws` (v produkci `wss://`)
- **Identifikace při připojení:**
  - Klient předá token a roli (např. přes query parametr `?token=<API_OR_TABLE_TOKEN>` nebo úvodní zprávu `auth`).
  - Podporované role: `table`, `bar`, `kitchen`, `waiter`, `admin`.

## 2. Jednotná obálka zpráv (JSON)

Všechny zprávy v obou směrech dodržují jednotný formát:

```json
{
  "type": "order.create",
  "requestId": "req-9f8a1c",
  "timestamp": "2026-12-01T14:30:00Z",
  "payload": {}
}
```

## 3. Zprávy Klient → Server

| Typ (`type`) | Kdo posílá | Popis | Klíčová pole v `payload` |
| :--- | :--- | :--- | :--- |
| `channel.subscribe` | Všichni | Přihlášení k odběru kanálu/místnosti | `channel` (např. `"table:4"`, `"station:bar"`) |
| `order.create` | Tablet | Vytvoření objednávky ze stolu | `tableId`, `items: [{ itemId, qty, note }]` |
| `order.update_status` | Výčep / Kuchyně / Číšník | Posun stavu objednávky ve stavovém automatu | `orderId`, `newStatus` |
| `order.cancel` | Tablet / Obsluha | Pokus o storno objednávky | `orderId`, `reason` |
| `table.call_waiter` | Tablet | Přivolání obsluhy ke stolu | `tableId`, `reason` (`"question"`, `"spill"`, `"other"`) |
| `table.request_bill` | Tablet | Žádost o účet | `tableId`, `paymentMethod` (`"card"`, `"cash"`), `split` |
| `ping` | Všichni | Heartbeat kontrola spojení | `{}` |

## 4. Zprávy Server → Klient

| Typ (`type`) | Komu jde (kanál) | Popis | Klíčová pole v `payload` |
| :--- | :--- | :--- | :--- |
| `order.created` | `table:<id>`, `station:bar`, `station:kitchen` | Nová objednávka (rozdělená podle sekce) | `orderId`, `tableId`, `items`, `status`, `etaMinutes` |
| `order.status_changed` | `table:<id>`, `staff:waiters`, příslušná stanice | Změna stavu objednávky | `orderId`, `oldStatus`, `newStatus`, `updatedAt` |
| `menu.availability_changed` | Všechny `table:*` | Změna dostupnosti položky (např. od partnera) | `itemId`, `available`, `reason` |
| `table.waiter_called` | `staff:waiters`, `table:<id>` | Notifikace pro obsluhu + potvrzení stolu | `tableId`, `reason`, `calledAt` |
| `table.bill_requested` | `staff:waiters`, `table:<id>` | Žádost o účet + vypočtená částka | `tableId`, `totalAmount`, `paymentMethod` |
| `pong` | Odesílatel `ping` | Odpověď na heartbeat | `serverTime` |
| `error` | Odesílatel chybné zprávy | Validace / chyba stavu | `code`, `message`, `requestId`, `details` |

## 5. Kódy chyb (`type: "error"`)

| Kód (`code`) | Význam |
| :--- | :--- |
| `INVALID_JSON` | Zpráva není validní JSON |
| `VALIDATION_ERROR` | Chybějící nebo neplatná pole v `payload` |
| `UNAUTHORIZED` | Chybějící nebo neplatná autentizace / oprávnění k místnosti |
| `INVALID_STATE_TRANSITION` | Nepovolený přechod ve stavovém automatu objednávky |
| `DUPLICATE_REQUEST` | Stejný `requestId` už byl zpracován (idempotence) |
| `PARTNER_UNAVAILABLE` | Partnerský systém je dočasně nedostupný (lokální akce proběhla / neproběhla dle kontraktu) |

## 6. Heartbeat a automatické znovupřipojení

- Klient posílá `ping` každých **25 sekund** (nebo reaguje na nativní WS Ping frame).
- Pokud server do **60 sekund** nedostane odpověď, spojení bezpečně uzavře a odhlásí klienta z místností.
- Klient při výpadku provádí automatický reconnect s exponenciálním zpožděním (`1s → 2s → 4s → max 30s`) a po znovupřipojení obnoví odběr svých kanálů + vyžádá aktuální stav stolu.
