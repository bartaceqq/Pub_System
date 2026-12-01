# Roadmapa projektu — Tři Schody (WebSocket)

> **Cílový termín 1. milníku:** 8. 12. 2026  
> **Poznámka:** Kód a dokumentaci navrhujeme modulárně kvůli inkrementálnímu vývoji (další požadavky přibudou v následujícím týdnu).

---

## Fáze 1: Domluva kontraktu a volba stacku *(1.–2. 12. 2026)*
- [ ] Zvolit tech stack pro WebSocket server a testovací klienty (např. Node.js/TypeScript, Python/FastAPI, C#/.NET).
- [ ] Domluvit s partnerskou dvojicí směr komunikace, endpointy, formát payloadů, podpis/autentizaci a chování při výpadku.
- [ ] Společně dopsat finální [kontrakt s partnerskou aplikací](partner-contract.md) do dokumentace obou projektů.
- [ ] Domluvit s druhou skupinou strukturu repozitáře a výchozí větev `main`.

## Fáze 2: Jádro WebSocket serveru a business logika *(3.–4. 12. 2026)*
- [ ] Inicializovat projekt v `websocket/src/` a nastavit základní WebSocket server.
- [ ] Implementovat autentizaci při připojení a správu místností/kanálů (`table:<id>`, `station:bar`, `station:kitchen`, `staff:waiters`).
- [ ] Implementovat validaci příchozích zpráv a jednotný formát chyb (`type: "error"`).
- [ ] Implementovat **stavový automat objednávky** (`CREATED` → `ACCEPTED` → `PREPARING` → `READY` → `SERVED` → `PAID` / `CANCELLED`).
- [ ] Implementovat **deduplikaci požadavků** pomocí `requestId` (idempotence).
- [ ] Přidat vlastní business logiku: automatické rozdělení položek (`bar` vs. `kitchen`), výpočet účtu stolu a odhad času přípravy (ETA).

## Fáze 3: Propojení s partnerem, odolnost a klient *(5.–6. 12. 2026)*
- [ ] Implementovat napojení na partnerskou aplikaci dle kontraktu (příjem a ověření webhooku / odchozí komunikace).
- [ ] Ošetřit nedostupnost partnerské aplikace (timeouty, degradovaný režim bez pádu tabletů, deduplikace příchozích událostí).
- [ ] Implementovat heartbeat (`ping`/`pong`) a automatické znovupřipojení (reconnect) včetně znovupřihlášení do kanálů.
- [ ] Připravit jednoduché webové UI simulující **tablet na stole** a **displej pro výčep/kuchyni/číšníky**.

## Fáze 4: Společné testování a odevzdání 1. milníku *(7.–8. 12. 2026)*
- [ ] Provést end-to-end test obou aplikací společně s partnerskou dvojicí.
- [ ] Otestovat chybové scénáře (neplatný JSON, nepovolený přechod stavu, duplicitní kliknutí, výpadek partnera, odpojení a návrat tabletu).
- [ ] Zaktualizovat [dokumentaci WebSocket rozhraní](websocket-api.md), [kontrakt](partner-contract.md) a přesný návod ke spuštění v [README](../README.md).
- [ ] Odevzdat a připravit funkční demo do **8. 12. 2026**.

---

## Fáze 5: Inkrementální rozšiřování *(po 8. 12. 2026)*
- [ ] Zapracovat dodatečné požadavky ze zadání pro další týden.
- [ ] Rozšířit business logiku (např. upozornění na zpožděné objednávky `order.delayed`, Happy Hour / limity účtu na stůl).
- [ ] Případné doplnění perzistence (databáze / ukládání historie objednávek a událostí) a vylepšení UI tabletu.
