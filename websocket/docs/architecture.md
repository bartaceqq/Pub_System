# Architektura systému — Tři Schody (WebSocket)

## Přehled zapojení

```text
[Tablety na stolech]  <== WebSocket ==>  [Tři Schody — Váš WS Server]  <== HTTP / Webhook ==>  [Partnerská aplikace]
[Výčep / Kuchyně]     <== WebSocket ==>          (místnosti,                                   (např. Webhook / REST:
[Číšníci]                                     stavový automat,                                  sklad, pokladna,
                                              business logika)                                  objednávkový hub...)
```

## Role a kanály (místnosti)

Aby každý klient dostával jen to, co skutečně potřebuje, server rozděluje WebSocket spojení do místností (*rooms / channels*):

- `table:<cislo>` (např. `table:4`) — tablet u konkrétního stolu; dostává stav vlastních objednávek, změny dostupnosti menu a potvrzení zavolání obsluhy.
- `station:bar` — displej na výčepu; dostává pouze nápojové položky a upozornění pro výčep.
- `station:kitchen` — displej v kuchyni; dostává pouze jídla.
- `staff:waiters` — číšníci; dostávají hotové položky k roznosu (`READY`), přivolání obsluhy a žádosti o účet.

## Povinné požadavky ze zadání — návrh řešení

### 1. Netriviální mechaniky
- **Stavový automat objednávky:**
  `CREATED` → `ACCEPTED` → `PREPARING` → `READY` → `SERVED` → `PAID`
  (případně `CANCELLED`, ale pouze ze stavů `CREATED` / `ACCEPTED` — nelze stornovat roztočené pivo nebo rozvařené jídlo).
- **Deduplikace požadavků (Idempotence):**
  Každá akce z tabletu nese `clientRequestId`. Při opakovaném odeslání (výpadek Wi-Fi + reconnect) server požadavek nezpracuje dvakrát.

### 2. Přidaná hodnota (business logika nad daty)
- **Automatický routing položek:** Jedna objednávka ze stolu se automaticky rozdělí do správných sekcí (`bar` vs. `kitchen`) a každá stanice vidí jen svou část.
- **Odhad čekací doby (ETA):** Dynamický výpočet podle aktuálního počtu rozpracovaných objednávek v kuchyni/na výčepu.
- **Hlídání prodlevy:** Pokud položka čeká ve frontě déle než definovaný limit, server automaticky rozešle upozornění s vyšší prioritou.
- **Sjednocení dat z partnerské aplikace:** Např. při příjmu události od partnera (vyprodaná surovina / potvrzení platby) server okamžitě přepočítá dostupnost položek a rozešle změnu všem připojeným tabletům.

### 3. Ošetření chyb a odolnost
- Validace každé příchozí WebSocket zprávy (neznámý typ, chybějící pole, neexistující stůl, nepovolený přechod stavu) → odpověď `error` se srozumitelným kódem.
- **Heartbeat (`ping` / `pong`)** pro detekci mrtvých spojení a **automatický reconnect** na klientovi.
- **Nedostupnost partnerské aplikace:** Tablety a lokální obsluha fungují dál v degradovaném režimu; události pro partnera se logují / zařadí k opakovanému odeslání a klient dostane jasnou informaci o stavu synchronizace.
