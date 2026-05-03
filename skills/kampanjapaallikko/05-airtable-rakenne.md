# 05 – Airtable-rakenne

> **Täytä base-ID, taulu-ID:t ja kenttä-ID:t omilla arvoillasi.** Rakenteen voit luoda Airtablessa joko tämän mallin mukaan tai mukauttaa kampanjasi tarpeisiin.

**Base:** [Basen nimi, esim. Vaalikampanja]
**Base ID:** `[appXXXXXXXXXXXXXX]`

> Base-ID löytyy Airtablen URLista: `airtable.com/<baseid>/...`. Taulu- ja kenttä-ID:t saa Airtable API:n / MCP:n kautta (esim. `Airtable:list_tables_for_base` ja `Airtable:get_table_schema`).

---

## Taulut

### Tasks (`[tblXXXXXXXXXXXXXX]`)
Kampanjan kaikki operatiiviset tehtävät.

| Kenttä | ID | Tyyppi |
|--------|----|--------|
| Tehtävä | `[fldXXXXXXXXXXXXXX]` | singleLineText (primary) |
| Kuvaus | `[fldXXXXXXXXXXXXXX]` | multilineText |
| Kampanjavaihe | `[fldXXXXXXXXXXXXXX]` | multipleRecordLinks → Kampanjavaiheiden aikataulu |
| Osa-alue | `[fldXXXXXXXXXXXXXX]` | singleSelect |
| Aktivointi | `[fldXXXXXXXXXXXXXX]` | date |
| Deadline | `[fldXXXXXXXXXXXXXX]` | date |
| Prioriteetti | `[fldXXXXXXXXXXXXXX]` | rating |
| Tilanne | `[fldXXXXXXXXXXXXXX]` | singleSelect |
| Vastuuhenkilö | `[fldXXXXXXXXXXXXXX]` | multipleRecordLinks → Tiimi |

---

### Kampanjavaiheiden aikataulu (`[tblXXXXXXXXXXXXXX]`)
Kampanjan viralliset vaiheet päivämäärineen.

| Kenttä | ID | Tyyppi |
|--------|----|--------|
| Kampanjavaihe | `[fldXXXXXXXXXXXXXX]` | singleLineText (primary) |
| Alkupäivä | `[fldXXXXXXXXXXXXXX]` | date |
| Loppupäivä | `[fldXXXXXXXXXXXXXX]` | date |
| Kuvaus | `[fldXXXXXXXXXXXXXX]` | multilineText |
| Tasks | `[fldXXXXXXXXXXXXXX]` | multipleRecordLinks → Tasks |
| Kesken tehtävät LKM | `[fldXXXXXXXXXXXXXX]` | rollup |

**Vaiheet (Eduskuntavaalit 2027):**
1. Valmistelu (23.3.2026 → liikkuva)
2. Ehdokkaana esiintyminen (liikkuva → 18.3.2027)
3. Loppukiri (18.3.2027 → 2.4.2027)
4. Vapaapudotus (3.4.2027 → 18.4.2027)
5. Jälkityöt (19.4.2027 → 31.5.2027)

> Muiden vaalien (kuntavaalit, eurovaalit, presidentinvaalit) ehdokas korvaa päivämäärät omilla vaalipäivämäärillään.

---

### Tiimi (`[tblXXXXXXXXXXXXXX]`)
Kampanjatiimin jäsenet, roolit ja yhteystiedot.

| Kenttä | ID | Tyyppi |
|--------|----|--------|
| Nimi | `[fldXXXXXXXXXXXXXX]` | singleLineText (primary) |
| Rooli | `[fldXXXXXXXXXXXXXX]` | singleSelect |
| Sähköposti | `[fldXXXXXXXXXXXXXX]` | email |
| Puhelin | `[fldXXXXXXXXXXXXXX]` | phoneNumber |
| Alue | `[fldXXXXXXXXXXXXXX]` | singleLineText |
| Muistiinpanot | `[fldXXXXXXXXXXXXXX]` | multilineText |
| Aktiivinen | `[fldXXXXXXXXXXXXXX]` | checkbox |
| Tasks | `[fldXXXXXXXXXXXXXX]` | multipleRecordLinks → Tasks |
| Alueet | `[fldXXXXXXXXXXXXXX]` | multipleRecordLinks → Alueet |

---

### Alueet (`[tblXXXXXXXXXXXXXX]`)
Kampanjan kohdealueet ja niiden tiedot.

| Kenttä | ID | Tyyppi |
|--------|----|--------|
| Kunnan nimi | `[fldXXXXXXXXXXXXXX]` | singleLineText (primary) |
| Alue | `[fldXXXXXXXXXXXXXX]` | singleLineText |
| Väkiluku | `[fldXXXXXXXXXXXXXX]` | number |
| Kuvaus | `[fldXXXXXXXXXXXXXX]` | multilineText |
| Vastuuhenkilö | `[fldXXXXXXXXXXXXXX]` | multipleRecordLinks → Tiimi |
| Aluetyyppi | `[fldXXXXXXXXXXXXXX]` | singleSelect |
