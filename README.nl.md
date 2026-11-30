[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Excel-sjabloon voor bouwkasstroom & geautomatiseerd S-curve-werkboek

<img width="1920" height="828" alt="afbeelding" src="https://github.com/user-attachments/assets/3dedcabb-bf31-4cc6-8f10-513988fa20ed" />

> **Zet uw Schedule of Values (offerteregels) en projectdata in enkele minuten om in een geautomatiseerde bouwkasstroomprognose, een Gantt-planning en een project-S-curve.** Gebouwd voor kleine en middelgrote aannemers, calculatoren en projectmanagers die duidelijke, klantklare financiële baselines in Excel willen — zonder $300+/month te betalen voor complexe enterprise-software.

![Apache License 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Excel%20%2B%20Free%20Web%20Demo-informational.svg)
![Tool Type](https://img.shields.io/badge/Tool-Construction%20Cash%20Flow%20%26%20S--Curve-success.svg)

> **Begin met het testen van de logica van planning naar kasstroom in de gratis browserdemo hieronder. Klaar om echte projecten offline te draaien, lokale auditsporen te bewaren en de tool bij elke offerte te hergebruiken? Pak de volledige Excel-werkboek.**
>
> **🌐 Test de logica gratis (2-minuten web-sandbox)** → [Start de interactieve webdemo voor bouwkasstroom](https://hyvoid.github.io/Schedule-Driven-Construction-Cash-Curve-Workbook/)
> 
> **📥 Download de volledige Excel-werkboek (.xlsx)** → [Bekijk alle functies en download het herbruikbare Excel-sjabloon bij Theseus Workshop](https://theseusworkshop.com/l/cfiphb?utm_source=github&utm_medium=GitHub%20README) *(Eenmalige aankoop · Geen maandelijkse SaaS-kosten · Voortdurend onderhouden)*

---

## Waarom de meeste bouwkasstroom-spreadsheets falen (3 kostbare blinde vlekken)

Als u ooit een op papier winstgevende opdracht won — om dan halverwege de bouw plots in een kasstroomkrapte te belanden —, dan bent u al de zwaarste regel in de bouwfinanciering tegengekomen: **kasstroom volgt de planning, niet het kalendergemiddelde.**

Veel groeiende aannemers en nieuwere projectmanagers vertrouwen op handmatig gebouwde spreadsheets die in drie voorspelbare valkuilen vallen:

### 1. De valkuil van het "vlakke gemiddelde" (Waarom het delen van de contractwaarde door maanden tot kasstroomkrapte leidt)
Stel dat u een **project van $600,000 met een looptijd van 6 maanden** wint. Een veelgemaakte fout is om elke maand $100,000 aan werk te plannen en te factureren.

In de echte bouw verloopt werk nooit in een rechte lijn — het volgt een **bouw-S-curve**:
- **Vroege fase (mobilisatie & vergunningen):** Langzame uitgaven en lage facturering.
- **Middenfase (piekoverlap):** Grondwerk, beton, staal- en houtconstructie en ruwe MEP-installaties vallen tegelijk samen. Eén maand kan eenvoudig **$180,000–$220,000** aan arbeid, onderaannemers en materiaalvoorfinanciering vereisen.
- **Late fase (afwerking & opleverlijst):** De activiteit neemt af naar 100% voltooiing.

Als u met vlakke gemiddelden prognosticeert, ziet u de **kasstroompiekmaand** pas aankomen als de facturen van onderaannemers al op uw bureau liggen.

### 2. De valkuil van "twee bestanden" (planning in het ene bestand, kasstroom in het andere)
Op een actieve bouwlocatie verschuiven data en doen zich wijzigingsopdrachten voor. Als uw Gantt-planning in het ene bestand staat en uw kasstroomprognose in een aparte spreadsheet, dan werkt het twee weken naar achteren zetten van *"Fundering"* uw maandelijkse kasstroomcurve nooit bij. Binnen kort zegt uw planning het ene en uw kasstroomprognose het andere, en neemt u beslissingen over werkkapitaal op basis van verouderde cijfers.

### 3. De valkuil van de "nep-vloeiende curve" (verborgen wiskunde die het vertrouwen van opdrachtgever en geldverstrekker ondermijnt)
Formules over meer dan 20 week- of maandkolommen slepen is saai en kwetsbaar. Eén gemiste cel of een gebroken bereik kan stilzwijgend $25,000 uit uw prognose laten vallen — of een mijlpaal dubbel tellen. De grafiek *lijkt* nog steeds een vloeiende S-curve, totdat een opdrachtgever, bank of projecttoetser merkt dat uw tijdgefaseerde cijfers niet meer 100% van het contract uitmaken.

---

## Hoe dit werkboek het oplost (Het planning-gestuurde principe)

U heeft geen Primavera P6, Procore of een boekhoudkundige graad nodig om dit op te lossen. U heeft slechts één duidelijke regel nodig: **voer uw offerteregels en data eenmalig in en laat één rekenmotor zowel uw planning als uw kasstroomcurve aansturen.**

```text
Your Bid List (Schedule of Values) + Planned Start & End Dates
                            │
                            ▼
          Automated Schedule-Driven Excel Engine
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
  Gantt Schedule      Cash Flow S-Curve    100% Bid Audit
 (When work runs)    (Peak cash periods)  (PASS / CHECK)
```

- **Geen dubbele invoer:** Wijzig een startdatum of offertebedrag eenmaal, en het Gantt-diagram, de maandelijkse/wekelijkse kasstroomcurve en de voortgangspercentages werken direct bij.
- **Gebouwd voor echte factureringsregels:** Schakel met één instelling tussen **lineaire pro-rata** (gelijkmatig verdeeld over actieve weken/maanden) en **lump-sum bij voltooiing** (100% vrijgave wanneer het item klaar is).
- **Automatische controle op aansluiting:** Het werkboek controleert voortdurend of uw tijdgefaseerde prognose exact gelijk is aan het oorspronkelijke offertetotaal en uitkomt op `100.00%` voltooiing — wat u een duidelijke **`PASS / CHECK`**-badge geeft voordat u het rapport deelt.

---

## Handmatige spreadsheets versus dit planning-gestuurde Excel-werkboek

| Dagelijkse worsteling van de aannemer | Handmatige DIY-spreadsheets | Dit planning-gestuurde werkboek |
| :--- | :--- | :--- |
| **Onverwachte krapte in werkkapitaal** | Vlakke maandgemiddelden verbergen wanneer zware vakken overlappen. | **Focus op kasstroompiek:** Markeert automatisch precies de weken of maanden met de hoogste waarde en kasbehoefte. |
| **Verschil tussen planning en kasstroom** | Het verschuiven van een startdatum verstoort de financiële prognose totdat u die handmatig corrigeert. | **Enige bron van waarheid:** Gantt-planning en kasstroom-S-curve halen dynamisch uit dezelfde tabel met offerteregels. |
| **Kolommen voor elke nieuwe opdracht opnieuw opbouwen** | Formules kopiëren voor 12-weken- versus 18-maandenprojecten verspilt uren. | **Zelfuitbreidende tijdlijn:** Schakelt soepel tussen week- en maandweergave en schaalt automatisch met uw projectdata. |
| **Gênende rekenfouten in vergaderingen** | Vloeiende grafieken kunnen gebroken sommen of weggelaten offerteregels verbergen. | **Ingebouwde auditstatus:** Controleert automatisch offertetotaal versus prognosetotaal en markeert afwijkingen voordat u het verstuurt. |
| **Fysieke voortgang (%) raden** | Het volgen van het geplande percentage gereed zijn vereist een aparte handmatige wegingstabel. | **Automatisch gewogen voortgang:** Zet dollarwaarden per periode automatisch om in cumulatieve geplande voortgang (van `0%` naar `100%`). |
| **Betalen voor opgeblazen enterprise-software** | Abonnementen van $300–$1,000+/month met functies die kleine teams nooit aanraken. | **Eenvoudig, voordelig Excel:** Betaal eenmalig, open in Microsoft Excel en krijg binnen enkele minuten klantklaar resultaat. |

---

## Van ruwe offerteblad tot klantklare S-curve in 4 stappen

Geen macro's om mee te worstelen, geen formules om te schrijven en geen steile leercurve:

1. **Stel de basis van uw project in (`00_CONFIG`)**  
   Kies uw valutasymbool, de tijdschaal (**wekelijks** of **maandelijks**) en de toewijzingsregel (**lineaire pro-rata** versus **lump-sum bij voltooiing**).

2. **Plak uw offerteregels en data (`01_INPUT`)**  
   Voeg uw Schedule of Values in: *itemcode, omschrijving, contractbedrag, geplande startdatum* en *geplande voltooiingsdatum*. De ingebouwde rijvalidatie vangt ontbrekende data of typefouten direct op voordat ze uw cijfers beïnvloeden.

3. **Bekijk uw automatisch gegenereerde planning en S-curve (`03_MODULE_A` en `04_MODULE_B`)**  
   - **Module A (planning- & Gantt-weergave):** Toont actieve vakvensters naast de wekelijkse/maandelijkse geplande voortgang (%).
   - **Module B (kasstroom- & S-curve-weergave):** Vat de totale contractwaarde, projectduur, de **kasbehoefte in de piekperiode** en cumulatieve S-curve-tabellen samen, klaar voor toetsing door management of geldverstrekker.

4. **Controleer `Audit: PASS` en hergebruik bij uw volgende offerte**  
   Bevestig dat uw aansluitstatus groen is, bewaar een schone basislijnkopie voor uw projectdossiers en hergebruik het hoofdsjabloon bij elke toekomstige calculatie.

---

## Gratis webdemo versus volledige herbruikbare Excel-werkboek (.xlsx)

Niet zeker of de workflow bij uw project past? Test de logica nu en beslis daarna of u de volledige offline Excel-werkboek voor dagelijks gebruik wilt.

| Functie | Gratis webapp-demo | Google Sheets-layoutvoorbeeld | Volledige Excel-werkboek (`.xlsx`) |
| :--- | :--- | :--- | :--- |
| **Het beste voor** | Het S-curve-concept in 2 minuten testen | Snelle visuele blik op tabbladen en layout | Echte offertes, actieve projecten en rapporten voor klant/geldverstrekker |
| **Onbeperkt projecten opslaan en hergebruiken** | Alleen browsersessie | Alleen-lezenvoorbeeld | **Ja — onbeperkte lokale projectkopieën** |
| **100% offline gegevensprivacy** | Draait in de browser | Cloudvoorbeeld | **Ja — offerteprijzen blijven op uw pc** |
| **Volledige dynamische-matrixmotor** | Vereenvoudigde webversie | Statisch voorbeeld* | **Volledige native Excel-formules en auditcontroles** |
| **Klantklare Gantt- en S-curve-afdrukken** | Basische weergave | Alleen voorbeeld | **Ja — opgemaakt voor opdrachtgevers, banken en AIA-preparatie** |
| **Prijs en updates** | Gratis | Gratis | **Eenmalige aankoop · Voortdurende bugfixes en updates** |

- **🌐 Probeer de gratis webdemo:** [Start de browser-sandbox](https://hyvoid.github.io/Schedule-Driven-Construction-Cash-Curve-Workbook/)
- **👀 Bekijk de spreadsheetlayout:** [Bekijk de alleen-lezenvoorbeeld in Google Sheets](https://docs.google.com/spreadsheets/d/1cosaKeNFCte7ThkHfIxc985elPG_3twP/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)
  > *\*Compatibiliteitsopmerking: Omdat de echte `.xlsx`-werkboek moderne Microsoft Excel-dynamische-matrixfuncties (`MAKEARRAY`, `SCAN`, `LET`, `HSTACK`) gebruikt, zodat u formules nooit handmatig hoeft te slepen, kan Google Sheets `#NAME?` weergeven in het alleen-lezenvoorbeeld. Dit is strikt een beperking van de Google Sheets-voorbeeldweergave — alle formules berekenen correct in Microsoft Excel (365 / 2021+).*
- **📥 Klaar voor echte projecten?** → **[Download de volledige Excel-werkboek voor bouwkasstroom (.xlsx)](https://theseusworkshop.com/l/cfiphb?utm_source=github&utm_medium=GitHub%20README)**

---

## Voor wie dit sjabloon is gemaakt

Dit werkboek is gemaakt voor mensen die op echte bouwprojecten meerdere petten dragen — waar georganiseerd overkomen, de kasstroom beschermen en snel beslissen belangrijker zijn dan het beheersen van enterprise-software:

- **Kleine en middelgrote hoofdaannemers:** Voorspel onderaannemerbetalingen tegenover verwachte voorschotfacturen, zodat u uw exacte werkkapitaalbehoefte weken van tevoren weet.
- **Nieuwe en groeiende bouwprojectmanagers:** Loop vergaderingen met de opdrachtgever, uitvoerder of bank binnen met een schone, aangesloten Gantt-planning en kasstroom-S-curve — zonder uw weekend aan Excel-formules te verspillen.
- **Calculatoren en pre-constructieteams:** Voer een stresstest uit of de kasstroomcurve van een offerte *vóór* ondertekening van het contract houdbaar is.
- **Opdrachtgevers, geldverstrekkers en projecttoetsers:** Controleer of de door de aannemer ingediende planning werkelijk aansluit op 100% van de Schedule of Values.

> **Eerlijke reikwijdte-check:** Deze tool is bewust gericht — één project, één bron van offerteregels, één rekenmotor en twee schone managementdashboards. Hij is **niet** bedoeld om volledige boekhoudpakketten (zoals QuickBooks/Sage) of zware enterprise-planners (zoals Primavera P6) te vervangen. Hij overbrugt de praktische kloof ertussen, zodat u binnen 10 minuten in plaats van 10 weken betrouwbare antwoorden krijgt.

---

## Over Theseus Workshop

**Theseus Workshop** bouwt praktische, direct bruikbare Excel-besluitvormingstoolkits voor kleine en middelgrote ondernemingen.

Onze filosofie is simpel: **u zou niet duizenden dollars per jaar hoeven te betalen voor opgeblazen enterprise-software om alleen maar een duidelijke, dagelijkse zakelijke beslissing op te lossen.** Elk werkboek in onze catalogus is gebouwd om:
- **Snel te adopteren:** Plak uw echte cijfers en krijg direct besluitklare resultaten.
- **Voordelig:** Betaal eenmalig voor een tool die zich al in uw eerste project terugverdient.
- **Gebouwd om lang mee te gaan:** Actief onderhouden, verfijnd en van bugs ontdaan op basis van echte gebruikersfeedback.

De centrale vraag achter elke tool die we bouwen:
> **Welke informatie moet op één duidelijke plek staan zodat u uw volgende zakelijke beslissing vol vertrouwen kunt nemen?**

---

## Technische details en formuletransparantie

<details>
<summary>Onder de motorkap: werkboekarchitectuur, dynamische-matrixformules en auditlogica (voor Excel-professionals en toetsers)</summary>

### Werkboekarchitectuur

Het werkboek gebruikt een **1-1-2-architectuur**:

- **1 invoerlaag** — `01_INPUT`
- **1 rekenmotor** — `02_ENGINE`
- **2 presentatieweergaven** — `03_MODULE_A` en `04_MODULE_B`
- **1 configuratie-/controlelaag** — `00_CONFIG`

Het centrale ontwerpbeginsel is dat de rekenmotor fungeert als de **enige bron van waarheid (SSOT)** voor het tijdgefaseerde projectmodel. Module A en Module B reconstrueren de planning of kasstroomcurve niet onafhankelijk; ze verbruiken de output van de motor.

```text
                    External Bid / Schedule Data
                              │
                              ▼
                 ┌──────────────────────────┐
                 │       01_INPUT           │
                 │   Bid Items & Dates      │
                 └────────────┬─────────────┘
                              │
                              │ referenced
                              ▼
        ┌───────────────────────────────────────────┐
        │                02_ENGINE                   │
        │                                             │
        │  Unified Timeline                           │
        │  Time-Phased Allocation                     │
        │  Progress Aggregation                       │
        │  Reconciliation & Integrity Checks          │
        └───────────────────┬─────────────────────────┘
                            │
                 ┌──────────┴──────────┐
                 ▼                     ▼
       ┌──────────────────┐   ┌─────────────────────┐
       │ 03_MODULE_A      │   │ 04_MODULE_B         │
       │ Schedule / Gantt │   │ Value / Cash Curve  │
       │ Planned Progress │   │ Period Value / S    │
       └──────────────────┘   └─────────────────────┘

                 ▲
                 │
       ┌─────────┴─────────┐
       │    00_CONFIG      │
       │ Currency          │
       │ Time Scale        │
       │ Allocation Rule   │
       │ Tolerance         │
       │ Warning Limit     │
       └───────────────────┘
```

### Lagen van het werkboek

| Blad | Rol | Hoofdgebruiker | Kernverantwoordelijkheid |
| :--- | :--- | :--- | :--- |
| `00_CONFIG` | Controlelaag | Modelbeheerder / analist | Centrale parameters en auditdrempels |
| `01_INPUT` | Gegevensinvoerlaag | Projectmanager / calculator | Projectmetagegevens en offerteregelsplanning |
| `02_ENGINE` | Rekenlaag | Beschermde backend | Tijdlijn, toewijzingsmatrix, aggregatie, aansluiting |
| `03_MODULE_A` | Presentatielaag | Projectmanager / uitvoerder / DOT-toetser | Planning en voortgangsweergave in Gantt-stijl |
| `04_MODULE_B` | Presentatielaag | Management / opdrachtgever / financiën | Geplande waarde, piekperiode en S-curve-weergave |

Het bronontwerp scheidt deze vijf bladen expliciet om cross-laagverontreiniging en dubbele gegevensinvoer te voorkomen.

### Kerngegevensstroom

Het model volgt een eenrichtings-pijplijn:

```text
Configuration
     │
     ▼
Input & Validation
     │
     ▼
Timeline Generation
     │
     ▼
Item x Period Allocation Matrix
     │
     ├───────────────┐
     ▼               ▼
Progress View     Cash/Value View
     │               │
     └───────┬───────┘
             ▼
       Audit / Reconciliation
```

De invoerlaag bevat projectmetagegevens en informatie over offerteregels. Elke invoerrij wordt gevalideerd voordat deze de rekenlaag binnenkomt. De motor bepaalt vervolgens de algemene projecttijdlijn en wijst de contractwaarde van elke offerteregel volgens de ingestelde toewijzingsregel toe aan actieve perioden.

### `00_CONFIG` — Controlelaag

De configuratielaag centraliseert vijf modelparameters:

| Parameter | Doel | Voorbeeld |
| :--- | :--- | :--- |
| `CFG_CURRENCY` | Valutasymbool voor rapportage | `$` |
| `CFG_TIME_SCALE` | Granulariteit van de tijdlijn | `Weekly` |
| `CFG_ALLOC_RULE` | Methode van tijdsfasering | `1` |
| `CFG_ROUND_TOLER` | Aansluitingstolerantie | `0.01` |
| `CFG_WARN_LIMIT` | Waarschuwingsdrempel | `0.00` |

Het ontwerpbeginsel is om bedrijfsconstanten niet in downstream-formules in te bedden. Configuratiewaarden worden in plaats daarvan vanuit de controlelaag gerefereerd.

### `01_INPUT` — Project- en offerteregelinvoer

Het invoerblad is de dagelijkse bedieningsinterface.

Metagegevens op projectniveau omvatten:

- `Project_Name`
- `Contract_Number`
- `County_Location`
- `Contractor_Name`
- `Schedule_Data_Date`

De tabel met offerteregels bevat:

- `Bid_Item_Code`
- `Bid_Item_Description`
- `Bid_Item_Amount`
- `Planned_Start_Date`
- `Planned_Completion_Date`
- `Manual_Weight_Pct`

Het systeem leidt vervolgens af:

- `Calculated_Duration_Days`
- `Calculated_Weight_Pct`
- `Row_Validation_Status`

De handmatige weging is optioneel. Als deze leeg wordt gelaten, leidt het model de effectieve weging af uit de waarde van de offerteregel.

### Invoervalidatie

De validatielaag op rijniveau controleert op:

```text
Missing description
        │
        ├── FAIL -> "Item description missing"
        │
Valid amount?
        │
        ├── FAIL -> "Amount must be > 0"
        │
Valid dates?
        │
        ├── FAIL -> "Start/end date missing"
        │
Completion >= Start?
        │
        ├── FAIL -> "Completion before start"
        │
        ▼
      PASS
```

Dit voorkomt dat misvormde rijen stilzwijgend in de tijdgefaseerde rekenmatrix terechtkomen.

### `02_ENGINE` — Enige rekenbron

De rekenmotor voert vier kernfuncties uit:

1. De vroegste geplande startdatum van het project bepalen.
2. De laatste geplande voltooiingsdatum van het project bepalen.
3. De wekelijkse of maandelijkse projecttijdlijn genereren.
4. Elke geldige offerteregel over de resulterende perioden verdelen.

Het aggregeert ook periodewaarden, berekent cumulatieve waarden en voortgangspercentages en onderhoudt de aansluitingscontroles.

De resulterende motoroutput omvat:

```text
Project_Min_Start
Project_Max_Finish
Project_Total_Periods

Timeline_Period_Index
Timeline_Period_Start
Timeline_Period_End

Period_Total_Planned_Value
Period_Total_Planned_Weight

Cumulative_Planned_Value
Cumulative_Progress_Pct

Audit_Bid_Total
Audit_Engine_Total
Audit_Variance_Amount
Audit_Final_Pct
Audit_System_Status
```

### Dynamische tijdlijngeneratie

De projecttijdlijn wordt horizontaal gegenereerd met dynamische matrices.

```excel
=SEQUENCE(1, $C$3, 1, 1)
```

De startdatum van elke periode wordt vervolgens afgeleid uit de ingestelde tijdschaal:

```excel
=LET(
    p_seq, I8#,
    scale, '00_CONFIG'!$C$4,
    IF(
        scale="Weekly",
        $B$3 + (p_seq - 1) * 7,
        EDATE(DATE(YEAR($B$3), MONTH($B$3), 1), p_seq - 1)
    )
)
```

Weekperioden gebruiken stappen van zeven dagen; maandperioden schrijden per kalendermaand voort. De einddata van perioden worden vervolgens afgeleid met `+6` dagen voor weekperioden of `EOMONTH` voor maandperioden.

### Tijdgefaseerde toewijzing

Elke offerteregel wordt tegenover elke projectperiode beoordeeld met behulp van intervaloverlaplogica.

Voor een offerteregel:

```text
Item Start ───────────────────── Item Finish
                 │
                 │ overlap
                 ▼
Period Start ─────────────── Period End
```

Een periode geldt als actief wanneer:

```text
Period End   >= Item Start
AND
Period Start <= Item Finish
```

De motor telt het aantal actieve perioden voor elke regel en gebruikt dat aantal als noemer voor de lineaire toewijzing.

Twee toewijzingsregels worden ondersteund:

**Regel 1 — Lineaire pro-rata**

```text
Period Allocation = Bid Item Amount / Number of Active Periods
```

**Regel 2 — Lump-sum bij voltooiing**

```text
If the item's completion date falls within the period:
    Period Allocation = 100% of Item Amount
Otherwise:
    Period Allocation = 0
```

De toewijzingsregel wordt centraal aangestuurd via `CFG_ALLOC_RULE`.

### Tweedimensionale toewijzingsmatrix

De kernmotor gebruikt `MAKEARRAY` om de regel-per-periode-matrix te bouwen.

Conceptueel:

```text
                         Project Period
                 W1       W2       W3       W4
              ┌────────┬────────┬────────┬────────┐
Item 001      │ value  │ value  │ value  │   0    │
              ├────────┼────────┼────────┼────────┤
Item 002      │   0    │ value  │ value  │ value  │
              ├────────┼────────┼────────┼────────┤
Item 003      │ value  │ value  │   0    │   0    │
              └────────┴────────┴────────┴────────┘
```

De werkelijke implementatie bepaalt het aantal rijen en kolommen dynamisch uit de invoer- en tijdlijnmatrices, waardoor handmatige formule-uitbreiding wordt vermeden.

### Aggregatie op periodeniveau

Zodra de regel-per-periode-matrix bestaat, aggregeert de motor elke kolom tot de totale geplande projectwaarde voor die periode.

```excel
=LET(
    n_cols, COLUMNS(I8#),
    n_rows, ROWS(A17#),
    matrix, TAKE(
        I17:INDEX(17:1048576, 17+n_rows-1, 9+n_cols-1),
        n_rows,
        n_cols
    ),
    BYCOL(matrix, LAMBDA(col, SUM(col)))
)
```

De resulterende periodewaarden worden vervolgens genormaliseerd tegen de totale contractwaarde om de geplande voortgangsbijdrage van de periode af te leiden.

### Cumulatieve S-curve-gegevens

De cumulatieve geplande waarde wordt gegenereerd met `SCAN`:

```excel
=LET(
    p_vals, I11#,
    SCAN(0, p_vals, LAMBDA(prev, curr, prev + curr))
)
```

De cumulatieve geplande voortgang wordt vervolgens berekend door de cumulatieve geplande waarde te delen door de totale contractwaarde:

```excel
=LET(
    cum_vals, I13#,
    total_val, $B$6,
    IF(total_val>0, cum_vals / total_val, 0)
)
```

Dit levert de onderliggende gegevens op voor de cumulatieve S-curves van het project voor geplande waarde en geplande voortgang.

### `03_MODULE_A` — Planning-/Gantt-weergave

Module A zet de tijdgefaseerde planning van de motor om in een bouwgerichte presentatie.

Deze bevat:

- project- en contractkoppen;
- datum van de gegevens;
- auditstatus;
- periodetijdlijn;
- geplande periodevoortgang;
- cumulatieve geplande voortgang;
- planning van offerteregels;
- dynamische Gantt-balken.

De Gantt-visualisatie wordt gegenereerd als een dynamische tekstmatrix in plaats van een verzameling handmatig geplaatste tekenobjecten.

De kernweergavelogica is conceptueel:

```text
If Period overlaps Item Schedule:
    render Gantt block
Otherwise:
    render blank
```

De resulterende matrix breidt zowel verticaal uit met extra offerteregels als horizontaal met extra projectperioden.

### `04_MODULE_B` — Geplande waarde / kasstroomcurve-weergave

Module B is de financiële weergave voor het management.

De belangrijkste KPI's zijn:

- Totale contractwaarde
- Projectduur
- Geplande waarde van de piekperiode
- Gezondheidsstatus van de audit

De gedetailleerde rapportagetabel bevat:

- periodelabel;
- datumreeks van de periode;
- geplande periodewaarde;
- cumulatieve geplande waarde;
- cumulatief geplande percentage.

De horizontale motoroutput wordt omgezet in een verticale managementtabel zodat deze natuurlijker kan worden gelezen, geëxporteerd of als grafiekbron gebruikt.

### Dynamische rapportagetransformatie

De rapportagetabel van Module B gebruikt één enkele dynamische-matrixconstructie:

```excel
=LET(
    p_seq, TRANSPOSE('02_ENGINE'!$I$8#),
    p_starts, TRANSPOSE('02_ENGINE'!$I$9#),
    p_ends, TRANSPOSE('02_ENGINE'!$I$10#),
    period_vals, TRANSPOSE('02_ENGINE'!$I$11#),
    cum_vals, TRANSPOSE('02_ENGINE'!$I$13#),
    cum_pcts, TRANSPOSE('02_ENGINE'!$I$14#),
    p_labels, "Week " & p_seq,
    date_ranges,
        TEXT(p_starts, "yyyy-mm-dd")
        & " ~ "
        & TEXT(p_ends, "yyyy-mm-dd"),
    HSTACK(
        p_labels,
        date_ranges,
        period_vals,
        cum_vals,
        cum_pcts
    )
)
```

Dit houdt het managementrapport gesynchroniseerd met de onderliggende projecttijdlijn in plaats van een apart onderhouden rapportagetabel te vereisen.

### Auditarchitectuur

Het model behandelt aansluiting als onderdeel van de berekening in plaats van als een laatste handmatige controle.

De belangrijkste invariante is:

```text
Original Bid Total = Time-Phased Engine Total
```

Het model verwacht daarnaast dat de cumulatieve geplande voortgang convergeert naar `100.00%`.

```text
                    ┌───────────────────────┐
                    │ Original Bid Total    │
                    └──────────┬────────────┘
                               │
                               ▼
                    ┌───────────────────────┐
                    │ Time-Phased Total     │
                    └──────────┬────────────┘
                               │
                               ▼
                    ┌───────────────────────┐
                    │ Variance within       │
                    │ configured tolerance? │
                    └──────────┬────────────┘
                               │
                               ▼
                    ┌───────────────────────┐
                    │ Final cumulative      │
                    │ progress = 100%?      │
                    └──────────┬────────────┘
                               │
                     ┌─────────┴─────────┐
                     ▼                   ▼
                  PASS                 CHECK
```

De centrale statusindicator combineert de waarde-aansluitingstest met de convergentietest van de eindvoortgang.

### Afhankelijkheidskaart van het werkboek

```text
00_CONFIG
    │
    ├── Currency
    ├── Time Scale
    ├── Allocation Rule
    ├── Reconciliation Tolerance
    └── Warning Threshold
             │
             ▼
01_INPUT
    │
    ├── Project Metadata
    └── Bid Items
             │
             ▼
02_ENGINE
    │
    ├── Global Dates
    ├── Timeline
    ├── Active Period Counts
    ├── Allocation Matrix
    ├── Period Planned Value
    ├── Cumulative Value
    ├── Cumulative Progress
    └── Audit Status
             │
       ┌─────┴─────┐
       ▼           ▼
03_MODULE_A   04_MODULE_B
 Schedule      Planned Value
 Gantt         Cash Curve
 Progress      S-Curve
```

</details>

---

## Maak uw bouwbesluittoolkit compleet

Kasstroomprognose is slechts één stap in het runnen van winstgevende projecten. Ontdek andere lichte, kant-en-klare Excel-sjablonen in onze serie **Bouw- en projectoperaties**:

- **[commercial-hvac-plumbing-bid-estimator](https://github.com/HyVoid/commercial-hvac-plumbing-bid-estimator)** — *Wat is een verdedigbare, controleerbare offerteprijs voor dit commerciële MEP-project?* — Schat en volg commerciële MEP-projectkosten van hoeveelheidsopname tot definitieve offerte-indiening.
- **[crew-scheduling-excel-template](https://github.com/HyVoid/crew-scheduling-excel-template)** — *Kan mijn huidige ploeg de werkbelasting aan als projectdata verschuiven en overlappen?* — Voorspel ploegbehoefte en personeelstekorten over een horizon van 12 maanden ter ondersteuning van de capaciteitsplanning in het veld.
- **[project-time-tracking-excel-template](https://github.com/HyVoid/project-time-tracking-excel-template)** — *Welke actieve projecten wijken af in arbeidskosten of marge?* — Analyseer de toedeling van arbeidskosten en winstgevendheid over actieve projectportefeuilles.
- **[workforce-planning-payroll-excel-dashboard](https://github.com/HyVoid/workforce-planning-payroll-excel-dashboard)** — *Verbruiken we gecontracteerde uren sneller dan gepland voordat overwerk uit de hand loopt?* — Consolideer loonkosten, gecontracteerde uren, overwerkverhoudingen en inzet van personeel.

<details>
<summary>Ontdek meer MKB-besluitvormingstoolkits van Theseus Workshop (operaties, financiën, horeca en vastgoed)</summary>

- **[Caf-audit-tool-for-efficient-reviews](https://github.com/HyVoid/Caf-audit-tool-for-efficient-reviews)** — Welke operationele dimensie kost de meeste omzet en vereist het financiële lek directe tussenkomst? — Zet gestructureerde caféwaarnemingen om in een gewogen diagnosescore, een schatting van het financiële lek en een geprioriteerde lijst met corrigerende maatregelen.
- **[Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit](https://github.com/HyVoid/Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit)** — Is de menukaart consistent geprijsd voor alle combinaties van toevoegingen en formaten, of zijn er verborgen prijsfouten die nog aan het licht komen? — Centraliseer de configuratie van het restaurantmenu, prijsregels voor toevoegingen en POS-klare menugegevens in één beheerde bron van waarheid.
- **[wedding-planner](https://github.com/HyVoid/wedding-planner)** — Welke taken, kosten en tijdlijnen voor bruiloftsplanning moeten worden gecoördineerd? — Coördineer leveranciersbeheer, taakopvolging en budgetcontrole over de volledige bruiloftsplanningsprocessen.
- **[manufacturing-capacity-planning-template](https://github.com/HyVoid/manufacturing-capacity-planning-template)** — Wordt de arbeidscapaciteit efficiënt benut of heeft de operatie andere personeelsbezetting of planning nodig? — Zet productieplannen en arbeidsgegevens om in capaciteitsbenutting, toedeling van arbeidskosten en personeelsbeslissingen.
- **[cin7-excel-reporting-template](https://github.com/HyVoid/cin7-excel-reporting-template)** — Wat zeggen de operationele gegevens van Cin7 over de bedrijfsprestaties? — Vertaal Cin7-voorraad- en operationele gegevens naar bruikbare inzichten in bedrijfsprestaties.
- **[employee-performance-dashboard-excel](https://github.com/HyVoid/employee-performance-dashboard-excel)** — Welke medewerkers en projecten lopen risico op falende oplevering en waar moet het management ingrijpen voordat deadlines verstrijken? — Koppel jaarlijkse werkplanning, uitvoeringsopvolging, gewogen prestatie-evaluatie en managementrapportage tot één doorlopende operationele workflow.
- **[rental-property-management-excel-template](https://github.com/HyVoid/rental-property-management-excel-template)** — Welke eenheden verliezen omzet door onopgemerkte leegstand en welke wisselingen van huurder vereisen directe actie? — Zet boekingsgegevens om in actuele bezettingsstatus, leegstandsinformatie en operationele waarschuwingen voor een volledige verhuurportefeuille.
- **[warehouse-billing-excel-template](https://github.com/HyVoid/warehouse-billing-excel-template)** — Zijn de facturatiekosten van het magazijn nauwkeurig en herleidbaar tot de onderliggende operationele administratie? — Bereken opslag-, behandelings- en transportkosten tot controleerbare klantfacturen.
- **[landed-cost-calculator-excel](https://github.com/HyVoid/landed-cost-calculator-excel)** — Waarom wijkt de landed cost per SKU in mijn ERP af van de API van de expediteur en welke toewijzingsmethode veroorzaakt de margerosie? — Stem landed-cost-berekeningen af op en vergelijk ze met een praktijksjabloon om SKU-verschillen in kostenverdeling terug te voeren naar de onderliggende boekhoudlogica.
- **[hoa-budget-accounting-spreadsheet](https://github.com/HyVoid/hoa-budget-accounting-spreadsheet)** — Worden onze HOA-gelden correct toegewezen en zitten we op koers met het budget? — Categoriseer transacties en genereer budgetafwijkingsrapporten voor het financieel beheer van de HOA.
- **[homeowner-management-excel-template](https://github.com/HyVoid/homeowner-management-excel-template)** — Wat zijn de werkelijke totale kosten van eigenaarschap, inclusief alle verborgen uitgaven? — Bereken de totale kosten van eigenaarschap door hypotheek, nutsvoorzieningen, onderhoud en kapitaalverbeteringen te integreren.
- **[shop-floor-mrp-kanban-excel-system](https://github.com/HyVoid/shop-floor-mrp-kanban-excel-system)** — Draait ons lasplan per ploeg zonder materiaaltekorten die de lijn stilleggen? — Bereken BOM-gestuurde materiaalbehoeften en Kanban-aanvulsignalen op basis van productieplannen per ploeg.

</details>

---

## Vragen, bugmeldingen en productupdates

We onderhouden de **Schedule-Driven Construction Cash Curve Workbook** actief om randgevallen op te lossen en elke formule betrouwbaar te houden in echte projecten. Gebruik de onderstaande kanalen zodat reproduceerbare defecten gescheiden blijven van algemene vragen en functie-ideeën:

- **Meld een reproduceerbaar technisch probleem:** [Open een bugmelding](https://github.com/HyVoid/Schedule-Driven-Construction-Cash-Curve-Workbook/issues/new?template=bug-report.yml). Vermeld de betrokken workflow, de Excel-versie en de stappen om het te reproduceren.
- **Stel een vraag over het gebruik:** [Theseus Workshop community Q&A](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions).
- **Stel een verbetering voor of bespreek een gebruiksgeval:** [Deel een idee](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas).
- **Volg productaankondigingen en versie-updates:** [Productupdates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates).

### Privacy en veilige voorbeelden

Publiceer geen vertrouwelijke bedrijfsinformatie over klanten, leveranciers, werknemers, vastgoedeigenaren, reizigers, huurders, transacties, boekingen, betalingen of anderszins in openbare GitHub Issues of Discussions. Voeg geen onbewerkt boekhoudkundige exports, bankafschriften, facturen, contracten, identiteitsdocumenten, inloggegevens of volledige operationele datasets toe.

Gebruik waar mogelijk synthetische voorbeelden. Als een echt voorbeeld nodig is, verwijder dan directe en indirecte identificatoren en commercieel gevoelige waarden. Kolomnamen, verzonnen voorbeeldrijen, bij benadering rijaantallen, exacte foutmeldingen en verwachte versus werkelijke resultaten zijn meestal voldoende om een probleem te reproduceren.

Upload voor gratis browserdemo's geen productiegegevens totdat u de huidige privacy- en gegevensverwerkingsinformatie van de demo onafhankelijk heeft beoordeeld en bevestigd dat gebruik ervan passend is. Deze README beweert niet dat browsergegevens alleen op uw apparaat worden verwerkt of nooit worden verzonden of bewaard.

## Licentie

Deze repository (documentatie en broncode van de openbare webdemo) is uitgebracht onder de **Apache License 2.0**. Zie het bestand [`LICENSE`](LICENSE) voor de volledige licentietekst.
