# Tři Schody — Real-time hospodský objednávkový systém (WebSocket)

Projekt do 4. ročníku (**WebSocket + dokumentace rozhraní**).

Aplikace zajišťuje komunikaci v reálném čase v hospodě **Tři Schody** — propojuje **tablety na stolech** s **obsluhou (výčep, kuchyně, číšníci)** a komunikuje s partnerskou aplikací druhé dvojice.

## Účel aplikace

- Hosté na stolech objednávají přes tablet a v reálném čase vidí stav své objednávky (přijato → připravuje se → hotovo → doručeno).
- Obsluha (výčep / kuchyně / číšníci) je přihlášená do svých WebSocket kanálů (místností) a okamžitě dostává relevantní události bez nutnosti obnovovat stránku.
- Aplikace obsahuje vlastní business logiku (stavový automat objednávky, filtrování/směrování podle sekce výčep/kuchyně, odhad čekací doby, deduplikace událostí) a reálně komunikuje s partnerskou aplikací.

## Dokumentace

- [Roadmapa projektu](docs/roadmap.md)
- [Architektura a business logika](docs/architecture.md)
- [Dokumentace WebSocket rozhraní](docs/websocket-api.md)
- [Kontrakt s partnerskou aplikací](docs/partner-contract.md)

## Struktura repozitáře

```text
websocket/
├── docs/
│   ├── roadmap.md            # Plán vývoje a milníky do odevzdání
│   ├── architecture.md       # Přehled architektury, rolí a netriviálních mechanik
│   ├── websocket-api.md      # Katalog WebSocket zpráv, místností, chyb a heartbeat
│   └── partner-contract.md   # Společný kontrakt s partnerskou dvojicí
├── src/                      # Zdrojový kód aplikace (doplní se po volbě stacku)
├── .gitignore
└── README.md
```

## Způsob spuštění

> *Doplní se po zvolení programovacího jazyka / frameworku (např. Node.js, Python, C#, Java).*

```bash
# TODO: instalační a spouštěcí příkazy
```
