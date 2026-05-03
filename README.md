# kampanjapaallikko-skilli

Sähköinen kampanjapäällikkö-skilli Vihreät-puolueen vaaliehdokkaille. Skilli muuttaa Claudesta kampanjasi sähköisen päällikön: se tuntee kampanjasi rakenteen, järjestelmät, aikataulun ja teemat, osaa luoda ja päivittää dokumentteja oikeisiin paikkoihin Airtablessa ja Notionissa, ja huomioi kampanjavaiheen vastauksissaan.

Tämä on **template** — ehdokas täyttää alatiedostojen `[PLACEHOLDER]`-kohdat omilla tiedoillaan ennen käyttöä.

## Sisältö

```
skills/kampanjapaallikko/
├── SKILL.md                       # rooli, alatiedostotaulu
├── 01-kampanja-perustiedot.md     # ehdokas, tavoitteet, alueet, aikajana
├── 02-jarjestelmakartta.md        # Airtable + Notion -tunnisteet
├── 03-toimintaohjeet.md           # missä tieto tallennetaan, kampanjavaiheen huomiointi
├── 04-notion-sivukartta.md        # tärkeät Notion-sivut + page_id:t
└── 05-airtable-rakenne.md         # taulujen ja kenttien rakenne
```

## Asennus

### Vaihtoehto 1: Plugin marketplace (Claude Code)

```
/plugin marketplace add uuteen-alyyn/kampanjapaallikko-skilli
/plugin install kampanjapaallikko-skilli
```

### Vaihtoehto 2: Git clone + symlink

```bash
git clone https://github.com/uuteen-alyyn/kampanjapaallikko-skilli.git
cp -r kampanjapaallikko-skilli/skills/kampanjapaallikko ~/.claude/skills/
```

### Vaihtoehto 3: ZIP-lataus GitHubin UI:sta

1. GitHub-sivulta "Code" → "Download ZIP"
2. Pura ja kopioi `skills/kampanjapaallikko` → `~/.claude/skills/`

## Käyttöönotto — täytä tiedostot

Kun olet asentanut skillin, käy seuraavat tiedostot läpi yksitellen ja täytä `[PLACEHOLDER]`-kohdat omilla tiedoillasi:

### 1. `01-kampanja-perustiedot.md`

Täytä:
- Ehdokkaan nimi, vaalipiiri, kotikunta
- Äänitavoite ja kampanjastartti
- Maantieteelliset painopisteet
- Pääteemat (3–5)

> Eduskuntavaalien 2027 päivämäärät on esitäytetty. Muille vaaleille (kuntavaalit, eurovaalit, presidentinvaalit) korvaa päivämäärät.

### 2. `02-jarjestelmakartta.md`

Täytä:
- **Airtable base-ID** (löytyy Airtablen URLista: `airtable.com/appXXXXXXXXXXXXXX/...`)
- **Notion-tietokannan ID + data_source_id** (saadaan Notion API:n / MCP:n kautta — esim. `Notion:notion-search` löytää sivut ja ID:t)

### 3. `04-notion-sivukartta.md`

Täytä jokaisen sivun page-ID. Sivunnimet ovat suosituksia — voit muuttaa kampanjasi tarpeisiin.

> Sivu-ID:n löydät Notion-sivun URLista: `notion.so/<workspace>/<sivun-nimi>-<page-id>`. Voit käyttää myös `Notion:notion-search`-MCP-työkalua löytääksesi sivut ja niiden ID:t.

### 4. `05-airtable-rakenne.md`

Täytä:
- Base-ID (sama kuin `02-jarjestelmakartta.md`:ssä)
- Taulujen `tbl...`-ID:t
- Kenttien `fld...`-ID:t

> Käytä `Airtable:list_tables_for_base` ja `Airtable:get_table_schema` MCP-työkaluja löytääksesi taulujen ja kenttien ID:t.

### 5. `03-toimintaohjeet.md`

Täytä `data_source_id` (sama kuin `02-jarjestelmakartta.md`:ssä).

## MCP-pino

Skilli toimii parhaiten kun seuraavat MCP-palvelimet ovat käytettävissä:

| MCP | Tarkoitus | Suositeltu? |
|-----|-----------|-------------|
| Airtable | Tehtävien, tiimin, alueiden ja kampanjavaiheiden hallinta | Pakollinen |
| Notion | Strategiadokumentit, kantadokumentit, kohderyhmäanalyysi | Pakollinen |
| Vihreä MCP | Puolueen viralliset kannat, vaalidata, tapahtumat | Vahvasti suositeltu |

Ilman näitä Claude voi yhä toimia kampanjapäällikkönä, mutta kysyy tietoja dialogissa kun niitä tarvitaan.

## Suhde muihin paketteihin

Tämä paketti pitää **kampanjadatan rakenteen ja säännöt**. Jos haluat myös viestintätyökaluja (twiitti-luonti, lehdistötiedote, mielipidekirjoitus, julkaisuanalyysi):

→ **[vihrea-viestinta-paketti](https://github.com/uuteen-alyyn/vihreat-some-skilli)** — 8 erillistä viestintä-skilliä jotka käyttävät tämän skillin antamaa kampanjakontekstia.

Suositeltu kombinaatio: asenna molemmat. `vihrea-viestinta`-paketti hakee tarvittaessa kampanjavaiheen ja alueet tästä skillistä.

## Suositeltu työnkulku

1. **Forkaa tämä repo** omalle GitHub-tilillesi (jos haluat säilyttää private-version omilla tiedoilla)
2. **Tee private-versio** missä `[PLACEHOLDER]`-kohdat on täytetty — tai pidä täytetty versio paikallisesti, älä committoi
3. **Tämä public template-versio pysyy puhdistettuna** — kun parannat skillin rakennetta, tee PR tähän repoon

## Lisenssi

Lisenssistä päätetään myöhemmin. Tämä paketti on tarkoitettu Vihreät-puolueen ehdokkaiden kesken jaeltavaksi.

## Tietoturva

Tämä paketti ei sisällä koodia eikä skriptejä — vain markdown-ohjeita Claudelle. Skilli ei kuitenkaan saa autopostata, lähettää viestejä tai muuta vastaavaa ilman ehdokkaan eksplisiittistä vahvistusta.
