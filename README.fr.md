[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Modèle Excel de flux de trésorerie de construction et classeur automatisé de courbe en S

<img width="1920" height="828" alt="image" src="https://github.com/user-attachments/assets/3dedcabb-bf31-4cc6-8f10-513988fa20ed" />

> **Transformez votre calendrier des valeurs (postes d'offre) et les dates du chantier en une prévision automatisée de flux de trésorerie de construction, un planning Gantt et une courbe en S du projet en quelques minutes.** Conçu pour les entrepreneurs de petite et moyenne taille, les estimateurs et les chefs de projet qui souhaitent des références financières claires, prêtes pour le client, dans Excel — sans payer $300+/month pour des logiciels d'entreprise complexes.

![Apache License 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Excel%20%2B%20Free%20Web%20Demo-informational.svg)
![Tool Type](https://img.shields.io/badge/Tool-Construction%20Cash%20Flow%20%26%20S--Curve-success.svg)

> **Commencez par tester la logique calendrier-trésorerie dans la démo navigateur gratuite ci-dessous. Prêt à gérer de vrais chantiers hors ligne, à conserver des pistes d'audit locales et à réutiliser l'outil pour chaque offre ? Procurez-vous le classeur Excel complet.**
>
> **🌐 Testez la logique gratuitement (bac à sable web de 2 min)** → [Lancer la démo web interactive de flux de trésorerie de construction](https://hyvoid.github.io/Schedule-Driven-Construction-Cash-Curve-Workbook/)
> 
> **📥 Obtenir le classeur Excel complet (.xlsx)** → [Voir toutes les fonctionnalités et télécharger le modèle Excel réutilisable sur Theseus Workshop](https://theseusworkshop.com/l/cfiphb?utm_source=github&utm_medium=GitHub%20README) *(Achat unique · Aucun abonnement SaaS mensuel · Maintenance continue)*

---

## Pourquoi la plupart des tableurs de flux de trésorerie de construction échouent (3 angles morts coûteux)

Si vous avez déjà remporté un chantier rentable sur le papier — pour ressentir soudain une tension de trésorerie à mi-parcours —, vous avez déjà rencontré la règle la plus difficile de la finance de construction : **la trésorerie suit le calendrier, pas la moyenne calendaire.**

De nombreux entrepreneurs en croissance et chefs de projet débutants s'appuient sur des tableurs artisanaux qui tombent dans trois pièges prévisibles :

### 1. Le piège de la "moyenne plate" (Pourquoi diviser la valeur du contrat par les mois provoque des tensions de trésorerie)
Supposons que vous remportiez un **projet de $600,000 sur 6 mois**. L'erreur courante consiste à prévoir $100,000 de travaux et à facturer chaque mois.

Dans la construction réelle, le travail ne suit jamais une ligne droite — il suit une **courbe en S de construction** :
- **Phase initiale (mobilisation et permis):** Dépenses lentes et faibles facturations.
- **Phase intermédiaire (chevauchement maximal):** Les travaux de terrassement, le béton, la charpente et les installations MEP en phase brute se télescopent en même temps. Un seul mois peut facilement exiger **$180,000–$220,000** en main-d'œuvre, sous-traitants et avances de matériaux.
- **Phase finale (finitions et liste des réserves):** L'activité diminue progressivement vers 100% d'achèvement.

Si vous prévoyez avec des moyennes plates, vous ne voyez pas arriver le **mois de pointe de trésorerie** avant que les factures des sous-traitants ne soient déjà sur votre bureau.

### 2. Le piège de la "dérive à deux fichiers" (calendrier dans une feuille, trésorerie dans une autre)
Sur un chantier actif, les dates glissent et des avenants surviennent. Lorsque votre planning Gantt se trouve dans un fichier et votre prévision de trésorerie dans un tableur séparé, reporter *"fondations"* de deux semaines ne met jamais à jour votre courbe de trésorerie mensuelle. Avant longtemps, votre calendrier dit une chose, votre prévision de trésorerie en dit une autre, et vous prenez des décisions de fonds de roulement sur des chiffres obsolètes.

### 3. Le piège de la "courbe lisse factice" (calculs cachés qui brisent la confiance du maître d'ouvrage et du prêteur)
Faire glisser des formules sur plus de 20 colonnes hebdomadaires ou mensuelles est fastidieux et fragile. Une cellule oubliée ou une plage rompue peut discrètement retirer $25,000 de votre prévision — ou comptabiliser deux fois un jalon. Le graphique *semble* toujours une courbe en S lisse, jusqu'à ce qu'un maître d'ouvrage, une banque ou un réviseur de projet remarque que vos chiffres échelonnés dans le temps ne totalisent plus 100% du contrat.

---

## Comment ce classeur résout le problème (le principe piloté par le calendrier)

Vous n'avez besoin ni de Primavera P6, ni de Procore, ni d'un diplôme de comptabilité pour corriger cela. Une seule règle claire suffit : **saisissez vos postes d'offre et vos dates une seule fois, et laissez un seul moteur de calcul piloter à la fois votre calendrier et votre courbe de trésorerie.**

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

- **Aucune double saisie:** Modifiez une date de début ou un montant d'offre une fois, et le diagramme de Gantt, la courbe de trésorerie mensuelle/hebdomadaire et les pourcentages d'avancement se mettent à jour immédiatement.
- **Conçu pour les règles de facturation réelles:** Basculez entre la **répartition proportionnelle linéaire** (étalée uniformément sur les semaines/mois actifs) et le **forfait à l'achèvement** (libération de 100% à la fin du poste) avec un seul paramètre.
- **Contrôle de rapprochement automatique:** Le classeur vérifie en continu que votre prévision échelonnée correspond exactement au total initial de l'offre et atteint `100.00%` d'achèvement — vous offrant un badge **`PASS / CHECK`** clair avant toute diffusion du rapport.

---

## Tableurs manuels contre ce classeur Excel piloté par le calendrier

| Difficulté quotidienne de l'entrepreneur | Tableurs manuels (DIY) | Ce classeur piloté par le calendrier |
| :--- | :--- | :--- |
| **Tensions de fonds de roulement surprises** | Les moyennes mensuelles plates masquent le chevauchement des corps de métier lourds. | **Projecteur sur la pointe de trésorerie:** Met automatiquement en évidence les semaines ou mois exacts affichant la valeur et le besoin de trésorerie les plus élevés. |
| **Décalage entre calendrier et trésorerie** | Déplacer une date de début casse la prévision financière jusqu'à ce que vous la corrigiez manuellement. | **Source unique de vérité:** Le planning Gantt et la courbe en S de trésorerie tirent dynamiquement leurs données du même tableau de postes d'offre. |
| **Reconstruire les colonnes à chaque nouveau chantier** | Copier-coller des formules pour des chantiers de 12 semaines ou de 18 mois fait perdre des heures. | **Chronologie auto-extensible:** Bascule proprement entre les vues hebdomadaire et mensuelle et s'adapte automatiquement aux dates de votre projet. |
| **Erreurs de calcul gênantes en réunion** | Des graphiques lisses peuvent masquer des sommes erronées ou des postes d'offre omis. | **Statut d'audit intégré:** Vérifie automatiquement le total de l'offre par rapport au total de la prévision et signale les écarts avant l'envoi. |
| **Estimer l'avancement physique (%)** | Suivre le pourcentage d'achèvement prévu nécessite une feuille de pondération manuelle distincte. | **Avancement pondéré automatiquement:** Convertit les valeurs en dollars par période en avancement prévu cumulé (de `0%` à `100%`) automatiquement. |
| **Payer pour des logiciels d'entreprise trop lourds** | Abonnements à $300–$1,000+/month avec des fonctionnalités que les petites équipes n'utilisent jamais. | **Excel simple et économique:** Payez une fois, ouvrez dans Microsoft Excel et obtenez des résultats prêts pour le client en quelques minutes. |

---

## De la feuille d'offre brute à la courbe en S prête pour le client en 4 étapes

Aucun macro à combattre, aucune formule à écrire et aucune courbe d'apprentissage raide :

1. **Définir les bases de votre chantier (`00_CONFIG`)**  
   Choisissez votre symbole monétaire, l'échelle de la chronologie (**hebdomadaire** ou **mensuelle**) et la règle de répartition (**proportionnelle linéaire** ou **forfait à l'achèvement**).

2. **Collez vos postes d'offre et vos dates (`01_INPUT`)**  
   Insérez votre calendrier des valeurs : *code d'article, description, montant du contrat, date de début prévue* et *date d'achèvement prévue*. La validation intégrée des lignes détecte immédiatement les dates manquantes ou les fautes de frappe avant qu'elles n'affectent vos chiffres.

3. **Vérifiez votre calendrier et votre courbe en S générés automatiquement (`03_MODULE_A` et `04_MODULE_B`)**  
   - **Module A (vue calendrier et Gantt):** Visualise les fenêtres d'activité des métiers avec l'avancement prévu hebdomadaire/mensuel (%).
   - **Module B (vue flux de trésorerie et courbe en S):** Récapitule la valeur totale du contrat, la durée du projet, le **besoin de trésorerie de la période de pointe** et les tableaux cumulés de courbe en S prêts pour la direction ou le prêteur.

4. **Vérifiez `Audit: PASS` et réutilisez pour votre prochaine offre**  
   Confirmez que votre état de rapprochement est au vert, enregistrez une copie propre de la référence pour les dossiers de votre projet et réutilisez le modèle maître pour chaque estimation future.

---

## Démo web gratuite contre classeur Excel complet réutilisable (.xlsx)

Vous n'êtes pas sûr que ce flux de travail convienne à votre projet ? Testez maintenant la logique, puis décidez si vous souhaitez le classeur Excel complet hors ligne pour un usage quotidien.

| Fonctionnalité | Démo d'application web gratuite | Aperçu de la mise en page Google Sheets | Classeur Excel complet (`.xlsx`) |
| :--- | :--- | :--- | :--- |
| **Idéal pour** | Tester le concept de courbe en S en 2 minutes | Coup d'œil rapide aux onglets et à la mise en page | Offres réelles, chantiers actifs et rapports client/prêteur |
| **Enregistrer et réutiliser un nombre illimité de projets** | Session de navigateur uniquement | Aperçu en lecture seule | **Oui — copies locales de projets illimitées** |
| **Confidentialité des données 100% hors ligne** | Fonctionne dans le navigateur | Aperçu cloud | **Oui — les prix d'offre restent sur votre PC** |
| **Moteur complet de tableaux dynamiques** | Version web simplifiée | Aperçu statique* | **Formules Excel natives complètes et contrôles d'audit** |
| **Impressions Gantt et courbe en S prêtes pour le client** | Vue de base | Aperçu uniquement | **Oui — formaté pour les maîtres d'ouvrage, les banques et la préparation AIA** |
| **Tarif et mises à jour** | Gratuit | Gratuit | **Achat unique · Corrections de bugs et mises à jour continues** |

- **🌐 Essayez la démo web gratuite:** [Lancer le bac à sable navigateur](https://hyvoid.github.io/Schedule-Driven-Construction-Cash-Curve-Workbook/)
- **👀 Apercevoir la mise en page du tableur:** [Voir l'aperçu en lecture seule sur Google Sheets](https://docs.google.com/spreadsheets/d/1cosaKeNFCte7ThkHfIxc985elPG_3twP/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true)
  > *\*Note de compatibilité : Comme le vrai classeur `.xlsx` utilise les fonctions modernes de tableaux dynamiques de Microsoft Excel (`MAKEARRAY`, `SCAN`, `LET`, `HSTACK`) afin que vous n'ayez jamais à faire glisser les formules manuellement, Google Sheets peut afficher `#NAME?` dans l'aperçu en lecture seule. Il s'agit strictement d'une limitation de l'aperçu de Google Sheets — toutes les formules sont calculées correctement dans Microsoft Excel (365 / 2021+).*
- **📥 Prêt pour de vrais chantiers ?** → **[Obtenir le classeur Excel complet de flux de trésorerie de construction (.xlsx)](https://theseusworkshop.com/l/cfiphb?utm_source=github&utm_medium=GitHub%20README)**

---

## À qui s'adresse ce modèle

Ce classeur est conçu pour les personnes qui portent plusieurs casquettes sur de vrais chantiers — où paraître organisé, protéger la trésorerie et décider vite comptent plus que la maîtrise des logiciels d'entreprise :

- **Petits et moyens entrepreneurs généraux:** Prévoyez les paiements aux sous-traitants par rapport aux facturations d'avancement attendues afin de connaître vos besoins précis en fonds de roulement plusieurs semaines à l'avance.
- **Chefs de projet de construction débutants et en croissance:** Arrivez aux réunions avec le maître d'ouvrage, le conducteur de travaux ou la banque avec un planning Gantt et une courbe en S de trésorerie propres et réconciliés — sans passer votre week-end à lutter contre les formules Excel.
- **Estimateurs et équipes de pré-construction:** Testez la résistance de la courbe de trésorerie d'une offre *avant* la signature du contrat.
- **Maîtres d'ouvrage, prêteurs et réviseurs de projet:** Vérifiez que le calendrier soumis par l'entrepreneur correspond réellement à 100% du calendrier des valeurs.

> **Vérification honnête du périmètre:** Cet outil est délibérément ciblé — un projet, une source de postes d'offre, un moteur de calcul et deux tableaux de bord de gestion clairs. Il n'est **pas** destiné à remplacer les suites comptables complètes (comme QuickBooks/Sage) ni les planificateurs d'entreprise lourds (comme Primavera P6). Il comble le fossé pratique entre les deux pour vous donner des réponses fiables en 10 minutes au lieu de 10 semaines.

---

## À propos de Theseus Workshop

**Theseus Workshop** conçoit des boîtes à outils décisionnelles Excel pratiques et prêtes à l'emploi pour les petites et moyennes entreprises.

Notre philosophie est simple : **vous ne devriez pas avoir à payer des milliers de dollars par an pour des logiciels d'entreprise trop lourds, uniquement pour résoudre une décision commerciale claire et quotidienne.** Chaque classeur de notre catalogue est conçu pour être :
- **Rapidement adopté:** Collez vos chiffres réels et obtenez immédiatement des résultats prêts à décider.
- **Économique:** Payez une seule fois pour un outil qui s'amortit dès votre premier projet.
- **Conçu pour durer:** Entretenu, affiné et corrigé activement grâce aux retours réels des utilisateurs.

La question centrale derrière chaque outil que nous créons :
> **Quelles informations doivent se trouver en un seul endroit clair pour que vous puissiez prendre votre prochaine décision commerciale en toute confiance ?**

---

## Détails techniques et transparence des formules

<details>
<summary>Sous le capot : architecture du classeur, formules de tableaux dynamiques et logique d'audit (pour les professionnels d'Excel et les réviseurs)</summary>

### Architecture du classeur

Le classeur utilise une **architecture 1-1-2** :

- **1 couche d'entrée** — `01_INPUT`
- **1 moteur de calcul** — `02_ENGINE`
- **2 vues de présentation** — `03_MODULE_A` et `04_MODULE_B`
- **1 couche de configuration/contrôle** — `00_CONFIG`

Le principe de conception central est que le moteur de calcul constitue la **source unique de vérité (SSOT)** du modèle de projet échelonné dans le temps. Les modules A et B ne reconstruisent pas indépendamment le calendrier ni la courbe de trésorerie : ils consomment les sorties du moteur.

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

### Couches du classeur

| Feuille | Rôle | Utilisateur principal | Responsabilité principale |
| :--- | :--- | :--- | :--- |
| `00_CONFIG` | Couche de contrôle | Responsable du modèle / analyste | Paramètres centraux et seuils d'audit |
| `01_INPUT` | Couche de saisie des données | Chef de projet / estimateur | Métadonnées du projet et calendrier des postes d'offre |
| `02_ENGINE` | Couche de calcul | Back-end protégé | Chronologie, matrice de répartition, agrégation, rapprochement |
| `03_MODULE_A` | Couche de présentation | Chef de projet / conducteur de travaux / réviseur DOT | Calendrier et vue d'avancement de type Gantt |
| `04_MODULE_B` | Couche de présentation | Direction / maître d'ouvrage / finances | Valeur prévue, période de pointe et vue de la courbe en S |

Le plan source sépare explicitement ces cinq feuilles afin d'éviter toute contamination entre couches et toute saisie de données en double.

### Flux de données principal

Le modèle suit un pipeline unidirectionnel :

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

La couche d'entrée contient les métadonnées du projet et les informations sur les postes d'offre. Chaque ligne d'entrée est validée avant d'entrer dans la couche de calcul. Le moteur détermine ensuite la chronologie globale du projet et répartit la valeur contractuelle de chaque poste d'offre sur les périodes actives selon la règle de répartition configurée.

### `00_CONFIG` — Couche de contrôle

La couche de configuration centralise cinq paramètres du modèle :

| Paramètre | Objectif | Exemple |
| :--- | :--- | :--- |
| `CFG_CURRENCY` | Symbole monétaire des rapports | `$` |
| `CFG_TIME_SCALE` | Granularité de la chronologie | `Weekly` |
| `CFG_ALLOC_RULE` | Méthode d'échelonnement dans le temps | `1` |
| `CFG_ROUND_TOLER` | Tolérance de rapprochement | `0.01` |
| `CFG_WARN_LIMIT` | Seuil d'avertissement | `0.00` |

Le principe de conception est d'éviter d'intégrer des constantes métier dans les formules en aval. Les valeurs de configuration sont référencées depuis la couche de contrôle.

### `01_INPUT` — Saisie du projet et des postes d'offre

La feuille d'entrée constitue l'interface d'utilisation courante.

Les métadonnées au niveau du projet comprennent :

- `Project_Name`
- `Contract_Number`
- `County_Location`
- `Contractor_Name`
- `Schedule_Data_Date`

Le tableau des postes d'offre contient :

- `Bid_Item_Code`
- `Bid_Item_Description`
- `Bid_Item_Amount`
- `Planned_Start_Date`
- `Planned_Completion_Date`
- `Manual_Weight_Pct`

Le système déduit ensuite :

- `Calculated_Duration_Days`
- `Calculated_Weight_Pct`
- `Row_Validation_Status`

La pondération manuelle est facultative. Lorsqu'elle est laissée vide, le modèle déduit la pondération effective de la valeur du poste d'offre.

### Validation des entrées

La couche de validation au niveau des lignes vérifie :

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

Cela empêche les lignes mal formées de se propager silencieusement dans la matrice de calcul échelonné.

### `02_ENGINE` — Source de calcul unique

Le moteur de calcul exécute quatre fonctions principales :

1. Déterminer la date de début prévue la plus ancienne du projet.
2. Déterminer la date d'achèvement prévue la plus tardive du projet.
3. Générer la chronologie hebdomadaire ou mensuelle du projet.
4. Répartir chaque poste d'offre valide sur les périodes résultantes.

Il agrège également les valeurs des périodes, calcule les valeurs cumulées et les pourcentages d'avancement, et maintient les contrôles de rapprochement.

Les sorties résultantes du moteur comprennent :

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

### Génération dynamique de la chronologie

La chronologie du projet est générée horizontalement à l'aide de tableaux dynamiques.

```excel
=SEQUENCE(1, $C$3, 1, 1)
```

La date de début de chaque période est ensuite déduite de l'échelle de temps configurée :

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

Les périodes hebdomadaires utilisent des pas de sept jours et les périodes mensuelles avancent d'un mois calendaire. Les dates de fin de période sont ensuite déduites soit avec `+6` jours pour les périodes hebdomadaires, soit avec `EOMONTH` pour les périodes mensuelles.

### Répartition échelonnée dans le temps

Chaque poste d'offre est évalué par rapport à chaque période du projet à l'aide d'une logique de chevauchement d'intervalles.

Pour un poste d'offre :

```text
Item Start ───────────────────── Item Finish
                 │
                 │ overlap
                 ▼
Period Start ─────────────── Period End
```

Une période est considérée comme active lorsque :

```text
Period End   >= Item Start
AND
Period Start <= Item Finish
```

Le moteur compte le nombre de périodes actives pour chaque poste et utilise ce nombre comme dénominateur pour la répartition linéaire.

Deux règles de répartition sont prises en charge :

**Règle 1 — Répartition proportionnelle linéaire**

```text
Period Allocation = Bid Item Amount / Number of Active Periods
```

**Règle 2 — Forfait à l'achèvement**

```text
If the item's completion date falls within the period:
    Period Allocation = 100% of Item Amount
Otherwise:
    Period Allocation = 0
```

La règle de répartition est contrôlée centralement via `CFG_ALLOC_RULE`.

### Matrice de répartition à deux dimensions

Le moteur principal utilise `MAKEARRAY` pour construire la matrice poste × période.

Conceptuellement :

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

L'implémentation réelle détermine dynamiquement le nombre de lignes et de colonnes à partir des tableaux d'entrée et de la chronologie, évitant ainsi l'extension manuelle des formules.

### Agrégation par période

Une fois la matrice poste × période établie, le moteur agrège chaque colonne en valeur prévue totale du projet pour cette période.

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

Les valeurs de période résultantes sont ensuite normalisées par rapport à la valeur totale du contrat afin de déduire la contribution d'avancement prévue de la période.

### Données cumulées de la courbe en S

La valeur prévue cumulée est générée avec `SCAN` :

```excel
=LET(
    p_vals, I11#,
    SCAN(0, p_vals, LAMBDA(prev, curr, prev + curr))
)
```

L'avancement prévu cumulé est ensuite calculé en divisant la valeur prévue cumulée par la valeur totale du contrat :

```excel
=LET(
    cum_vals, I13#,
    total_val, $B$6,
    IF(total_val>0, cum_vals / total_val, 0)
)
```

Cela produit les données sous-jacentes des courbes en S cumulées du projet pour la valeur prévue et l'avancement prévu.

### `03_MODULE_A` — Vue calendrier / Gantt

Le module A convertit le calendrier échelonné du moteur en une présentation orientée construction.

Il contient :

- en-têtes du projet et du contrat ;
- date des données ;
- état d'audit ;
- chronologie des périodes ;
- avancement prévu de la période ;
- avancement prévu cumulé ;
- calendrier des postes d'offre ;
- barres Gantt dynamiques.

La visualisation Gantt est générée sous forme de matrice textuelle dynamique plutôt que comme un ensemble d'objets graphiques positionnés manuellement.

La logique d'affichage principale est conceptuellement :

```text
If Period overlaps Item Schedule:
    render Gantt block
Otherwise:
    render blank
```

Le tableau résultant s'étend verticalement avec des postes d'offre supplémentaires et horizontalement avec des périodes de projet supplémentaires.

### `04_MODULE_B` — Vue valeur prévue / courbe de trésorerie

Le module B est la vue financière destinée à la direction.

Ses principaux indicateurs de performance (KPI) sont :

- Valeur totale du contrat
- Durée du projet
- Valeur prévue de la période de pointe
- État de santé de l'audit

Son tableau de reporting détaillé contient :

- libellé de la période ;
- plage de dates de la période ;
- valeur prévue de la période ;
- valeur prévue cumulée ;
- pourcentage prévu cumulé.

La sortie horizontale du moteur est transformée en un tableau de gestion vertical afin de pouvoir être lue plus naturellement, exportée ou utilisée comme source de graphique.

### Transformation dynamique du reporting

Le tableau de reporting du module B utilise une seule construction de tableau dynamique :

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

Cela maintient le rapport de gestion synchronisé avec la chronologie sous-jacente du projet, sans nécessiter de tableau de reporting entretenu séparément.

### Architecture d'audit

Le modèle traite le rapprochement comme une partie du calcul et non comme une revue manuelle finale.

L'invariant principal est :

```text
Original Bid Total = Time-Phased Engine Total
```

Le modèle attend également que l'avancement prévu cumulé converge vers `100.00%`.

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

L'indicateur d'état central combine le test de rapprochement de la valeur avec le test de convergence de l'avancement final.

### Carte des dépendances du classeur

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

## Complétez votre boîte à outils décisionnelle de construction

La prévision de trésorerie n'est qu'une étape dans la gestion de chantiers rentables. Découvrez d'autres modèles Excel légers et prêts à l'emploi dans notre série **Construction et opérations de projet** :

- **[commercial-hvac-plumbing-bid-estimator](https://github.com/HyVoid/commercial-hvac-plumbing-bid-estimator)** — *Quel prix d'offre défendable et auditable pour ce projet MEP commercial ?* — Estimez et suivez les coûts des projets MEP commerciaux, du métré à la soumission finale de l'offre.
- **[crew-scheduling-excel-template](https://github.com/HyVoid/crew-scheduling-excel-template)** — *Mon équipe actuelle absorbera-t-elle la charge lorsque les dates du projet glissent et se chevauchent ?* — Prévoyez les besoins en équipe et les manques d'effectifs sur un horizon de 12 mois pour appuyer la planification des capacités sur le terrain.
- **[project-time-tracking-excel-template](https://github.com/HyVoid/project-time-tracking-excel-template)** — *Quels chantiers actifs dérivent en coût de main-d'œuvre ou en marge ?* — Analysez la répartition des coûts de main-d'œuvre et la rentabilité des portefeuilles de projets actifs.
- **[workforce-planning-payroll-excel-dashboard](https://github.com/HyVoid/workforce-planning-payroll-excel-dashboard)** — *Consommons-nous les heures contractuelles plus vite que prévu avant que les heures supplémentaires ne s'emballent ?* — Consolidez les dépenses de paie, les heures contractuelles, les taux d'heures supplémentaires et l'utilisation de la main-d'œuvre.

<details>
<summary>Découvrez d'autres boîtes à outils décisionnelles pour PME de Theseus Workshop (opérations, finance, hôtellerie et immobilier)</summary>

- **[Caf-audit-tool-for-efficient-reviews](https://github.com/HyVoid/Caf-audit-tool-for-efficient-reviews)** — Quelle dimension opérationnelle coûte le plus de chiffre d'affaires et la fuite financière exige-t-elle une intervention immédiate ? — Convertissez des observations structurées de café en un score diagnostique pondéré, une estimation de la fuite financière et une liste d'actions correctives priorisées.
- **[Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit](https://github.com/HyVoid/Restaurant-Menu-Configuration-Modifier-Pricing-Toolkit)** — La carte est-elle tarifée de façon cohérente pour toutes les combinaisons de suppléments et toutes les tailles, ou existe-t-il des erreurs de prix cachées qui attendent de se révéler ? — Centralisez la configuration du menu de restaurant, les règles de tarification des suppléments et les données de menu prêtes pour le POS dans une source unique de vérité gouvernée.
- **[wedding-planner](https://github.com/HyVoid/wedding-planner)** — Quelles tâches, quels coûts et quels délais de préparation de mariage doivent être coordonnés ? — Coordonnez la gestion des prestataires, le suivi des tâches et le contrôle budgétaire tout au long des flux de préparation de mariage.
- **[manufacturing-capacity-planning-template](https://github.com/HyVoid/manufacturing-capacity-planning-template)** — La capacité de main-d'œuvre est-elle utilisée efficacement ou l'exploitation a-t-elle besoin d'un autre effectif ou d'une autre planification ? — Transformez les plans de production et les données de main-d'œuvre en taux d'utilisation des capacités, répartition des coûts de main-d'œuvre et décisions d'effectifs.
- **[cin7-excel-reporting-template](https://github.com/HyVoid/cin7-excel-reporting-template)** — Que révèlent les données d'exploitation Cin7 sur la performance de l'entreprise ? — Convertissez les données d'inventaire et d'exploitation de Cin7 en informations exploitables sur la performance de l'entreprise.
- **[employee-performance-dashboard-excel](https://github.com/HyVoid/employee-performance-dashboard-excel)** — Quels employés et quels projets risquent un échec de livraison et où la direction doit-elle intervenir avant l'expiration des délais ? — Reliez la planification annuelle du travail, le suivi d'exécution, l'évaluation pondérée de la performance et le reporting de gestion en un flux opérationnel continu.
- **[rental-property-management-excel-template](https://github.com/HyVoid/rental-property-management-excel-template)** — Quels logements perdent des revenus à cause d'une vacance non détectée et quels changements de locataire exigent une action immédiate ? — Convertissez les réservations en statut d'occupation en temps réel, en informations sur la vacance et en alertes opérationnelles pour l'ensemble d'un portefeuille locatif.
- **[warehouse-billing-excel-template](https://github.com/HyVoid/warehouse-billing-excel-template)** — Les frais de facturation de l'entrepôt sont-ils exacts et traçables jusqu'aux registres d'exploitation sous-jacents ? — Calculez les frais de stockage, de manutention et de transport en relevés de facturation client auditables.
- **[landed-cost-calculator-excel](https://github.com/HyVoid/landed-cost-calculator-excel)** — Pourquoi le coût rendu au niveau SKU de mon ERP diffère-t-il de l'API du transitaire, et quelle méthode de répartition provoque l'érosion de la marge ? — Rapprochez et comparez les calculs de coût rendu à un modèle professionnel afin de retracer les écarts de répartition par SKU jusqu'à leur logique comptable sous-jacente.
- **[hoa-budget-accounting-spreadsheet](https://github.com/HyVoid/hoa-budget-accounting-spreadsheet)** — Nos fonds d'HOA sont-ils correctement répartis et notre budget est-il respecté ? — Classez les transactions et générez des rapports d'écart budgétaire pour la gestion financière de l'HOA.
- **[homeowner-management-excel-template](https://github.com/HyVoid/homeowner-management-excel-template)** — Quel est le coût total réel de la propriété immobilière, y compris toutes les dépenses cachées ? — Calculez le coût total de l'accession à la propriété en intégrant l'hypothèque, les services publics, l'entretien et les améliorations capitalistiques.
- **[shop-floor-mrp-kanban-excel-system](https://github.com/HyVoid/shop-floor-mrp-kanban-excel-system)** — Notre planning de soudage par poste fonctionnera-t-il sans pénuries de matériel arrêtant la ligne ? — Calculez les besoins en matériaux pilotés par la BOM et les signaux de réapprovisionnement Kanban à partir des plans de production par poste.

</details>

---

## Questions, signalements de bugs et mises à jour du produit

Nous maintenons activement le **Schedule-Driven Construction Cash Curve Workbook** afin de corriger les cas limites et de garder chaque formule fiable sur de vrais chantiers. Utilisez les canaux ci-dessous pour que les défauts reproductibles restent séparés des questions générales et des idées de fonctionnalités :

- **Signaler un problème technique reproductible:** [Ouvrir un rapport de bug](https://github.com/HyVoid/Schedule-Driven-Construction-Cash-Curve-Workbook/issues/new?template=bug-report.yml). Indiquez le flux de travail concerné, la version d'Excel et les étapes de reproduction.
- **Poser une question d'utilisation:** [Questions-réponses de la communauté Theseus Workshop](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions).
- **Proposer une amélioration ou discuter d'un cas d'usage:** [Partager une idée](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas).
- **Suivre les annonces produit et les mises à jour de version:** [Mises à jour du produit](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates).

### Confidentialité et exemples sûrs

Ne publiez pas d'informations commerciales confidentielles concernant des clients, fournisseurs, employés, propriétaires, voyageurs, locataires, transactions, réservations, paiements ou autres dans les Issues ou Discussions publiques de GitHub. N'attachez pas d'exports comptables non masqués, de relevés bancaires, de factures, de contrats, de pièces d'identité, d'identifiants ou de jeux de données opérationnelles complets.

Utilisez des exemples synthétiques dans la mesure du possible. Si un exemple réel est nécessaire, supprimez les identifiants directs et indirects ainsi que les valeurs commercialement sensibles. Les noms de colonnes, les lignes d'exemple fictives, les nombres de lignes approximatifs, les messages d'erreur exacts et les résultats attendus par rapport aux résultats réels suffisent généralement à reproduire un problème.

Pour toute démo gratuite dans le navigateur, ne téléversez pas de données de production avant d'avoir examiné de manière indépendante les informations actuelles de confidentialité et de traitement des données de la démo et confirmé que son utilisation est appropriée. Ce README ne prétend pas que les données du navigateur sont traitées uniquement sur votre appareil, ni qu'elles ne sont jamais transmises ou conservées.

## Licence

Ce dépôt (documentation et source de la démo web ouverte) est publié sous **Apache License 2.0**. Consultez le fichier [`LICENSE`](LICENSE) pour le texte intégral de la licence.
