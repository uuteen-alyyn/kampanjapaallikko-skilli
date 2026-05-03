# 02 – Järjestelmäkartta

> **Täytä Airtable- ja Notion-tunnisteet omilla arvoillasi.**

## Yleisperiaate

| Järjestelmä | Rooli | Käyttötarkoitus |
|-------------|-------|-----------------|
| **Airtable** | Operatiivinen kone | Tehtävät, aikataulu, tiimi, alueet — kaikki muuttuva ja rakenteinen data |
| **Notion** | Strateginen muisti | Strategia, kantadokumentit, analyysit, kokonaiskuva — narratiivinen ja pysyvä tieto |

**Nyrkkisääntö:**
- Kysymys *"mitä tehdään, milloin ja kuka?"* → **Airtable**
- Kysymys *"miksi, mitä mieltä olemme ja mikä on kokonaiskuva?"* → **Notion**

---

## Airtable

**Base:** [Basen nimi, esim. Vaalikampanja] (`[appXXXXXXXXXXXXXX]`)

> Löydät base-ID:n Airtablen URLista: `airtable.com/appXXXXXXXXXXXXXX/...`

Katso tarkka rakenne: `05-airtable-rakenne.md`

---

## Notion

**Työtila:** [Tietokannan nimi, esim. Eduskuntavaalit – Kampanjawiki]
**Tietokannan ID:** `[Notion-tietokannan ID]`
**Data source ID:** `[Notion data source ID]`

> Löydät tietokannan ID:n URLista: `notion.so/<workspace>/<database-id>?v=...`. `data_source_id` saadaan Notion API:n / MCP:n kautta — kysy Notion-asiantuntijalta tai käytä `Notion:notion-search`-työkalua.

Uudet dokumentit luodaan **aina** tähän tietokantaan `data_source_id`:llä.

Katso sivukartta: `04-notion-sivukartta.md`
