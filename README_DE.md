# DataCo Smart Supply Chain — End-to-End BI-Analyse & Management Reporting

[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20%7C%20Service-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![SQL](https://img.shields.io/badge/SQL-Staging%20%26%20ETL-336791?logo=postgresql&logoColor=white)](sql/dataco_staging.sql)
[![DAX](https://img.shields.io/badge/DAX-Sternschema%20%26%20Calc%20Groups-0078D4)](dax/dataco_measures.dax)

> **Sprache / Language:** Deutsch | [English](README.md)

## Projektüberblick (Executive Summary)
Dieses Business-Intelligence-Abschlussprojekt analysiert den **DataCo Smart Supply Chain Datensatz** (180.519 Bestellzeilen, 65.752 eindeutige Bestellungen) und übersetzt operative Rohdaten in eine entscheidungsrelevante **Data Story** für die Geschäftsleitung. Grundlage bildet ein performantes **Sternschema (Star Schema)** in Power BI.

---

## Zentrale Geschäftskennzahlen (KPIs)

| Kennzahl | Wert | Kontext |
| :--- | :--- | :--- |
| **Gesamtumsatz** | **$36,78 Mio.** | +0,9 % YoY Wachstum ($36,45 Mio. Vorjahr) |
| **Gesamtgewinn** | **$3,97 Mio.** | 12,00 % Gewinnmarge |
| **Anzahl Bestellungen** | **65.752** (~66 Tsd.) | 63 Tsd. gelieferte Bestellungen (4,34 % Stornoquote) |
| **Gesamtverlust** | **-$3,88 Mio.** | 25 Tsd. verlustbringende Bestellungen (-11,75 % Verlustanteil) |
| **Effektiver Rabatt** | **10,14 %** | $3,73 Mio. gewährte Gesamtrabatte |
| **Verspätete Lieferungen %** | **54,82 %** | Ø aktuelle Lieferdauer: 3,50 Tage |
| **Kritische Auftragsquote %** | **37,49 %** | Bestellungen mit Verlust- und/oder Verspätungsrisiko |

---

## Aufbau des Power-BI-Berichts (5 Seiten)

1. **Titel Seite („Womit fangen wir an?“)**  
   Zentrales Navigations-Hub mit den 4 Leitfragen der Geschäftsleitung.
2. **Executive Overview**  
   Überblick über Gesamtumsatz ($36,78 Mio.), Gewinn ($3,97 Mio.), Zeitverlauf von Bestellungen & Umsätzen (2015–2018), Produktkategorien sowie die umsatzstärksten Regionen (*Western Europe $5,9 Mio.*, *Central America $5,7 Mio.*, *South America $3,0 Mio.*).
3. **Lieferkette & Logistik**  
   Vergleich von aktueller vs. geplanter Lieferdauer je Versandmodus (*Same Day*, *First Class*, *Second Class*, *Standard Class*), Entwicklung der Lieferverspätungen, Top-5-Verspätungsregionen (*Western Europe 55,79 %*, *Southeast Asia 55,58 %*) sowie ein **Zerlegungsbaum (Decomposition Tree)** zur Ursachenanalyse.
4. **Profitabilität & Diskontrisiko**  
   Analyse der Margenerosion durch ein **Streudiagramm (Rabatt % vs. Gewinnmarge %)** mit Ziel-, Misch-, Prüf- und Gefahrenzone, regionalem Verlustanteil nach Kundensegment (*Consumer*, *Corporate*, *Home Office*) sowie KI-gestützten **Wichtigsten Einflussfaktoren**.
5. **Details & Drillthrough Seite**  
   Granulare Audit-Matrix auf `order_id`-Ebene mit dynamischer **`Time Intelligence` Calculation Group** (*Current*, *Prior_Year*, *YoY_Variance*) zur Identifikation konkreter Problem-Bestellungen.

---


---

## Dashboard-Vorschau

### 1. Titel Seite & Navigation
![Titel Seite](docs/images/01_Title_Page.png)

### 2. Executive Overview
![Executive Overview](docs/images/02_Executive_Overview.png)

### 3. Lieferkette & Logistik
![Lieferkette & Logistik](docs/images/03_Supply_Chain_Logistics.png)

### 4. Profitabilität & Diskontrisiko
![Profitabilität & Diskontrisiko](docs/images/04_Profitability_Discount_Risk.png)

### 5. Details & Drillthrough
![Drillthrough Audit](docs/images/05_Drillthrough_Audit.png)

> Der vollständige PDF-Bericht und die Projektdokumentation (DOCX) befinden sich im Ordner [`docs/`](docs/).

---

## Technologie-Stack & Datenmodellierung

* **SQL Staging (`sql/`):** Relationale Staging-Tabelle (`stg_dataco_supply_chain`) mit exakten Datentypen (`NUMERIC(12,2)`, `INT`, `VARCHAR`) zur Entlastung von VertiPaq.
* **Power Query (ETL / M):** Festkomma-Währungsformate, Textbereinigung (`Trim`/`Clean`), DSGVO-konforme Entfernung sensibler Spalten (`customer_email`, `customer_password`, Bild-URLs) und Null-Value-Handling.
* **Sternschema (Star Schema):**
  * **Faktentabelle:** `fact_order_line`
  * **Dimensionstabellen:** `Dim_Date`, `dim_customer`, `dim_product`, `dim_shipping`, `dim_payment`, `dim_order_details`
* **DAX-Optimierung:**
  * Redundante Zeitintelligenz-Measures (`_PY`, `_YoY_Growth_%`, `_YTD`) wurden über eine **`Time Intelligence` Calculation Group** konsolidiert.
  * Numerischer Sortierschlüssel `YearMonthSort` in `Dim_Date` sichert chronologische Zeitachsen.

---

## Projektstruktur

```text
DataCo_SupplyChain_BI_Project/
├── README.md                  # Englische Projektdokumentation
├── README_DE.md               # Deutsche Projektdokumentation
├── .gitignore                 # Ignore-Regeln für Power BI & OS
├── sql/
│   └── dataco_staging.sql     # SQL Staging- & Tabellenschema-Skript
├── dax/
│   ├── dim_date.dax           # Chronologisch sortierte DAX-Datumstabelle
│   ├── dataco_measures.dax    # Kern- & Drillthrough-Audit-Measures
│   └── calculation_groups.dax # Time Intelligence Calculation Group Logik
├── docs/
│   └── images/                # Platzhalter für Screenshots & PDF-Export
├── powerbi/
│   └── .gitkeep               # Platzhalter für die .pbix-Datei
└── data/
    └── .gitkeep               # Platzhalter für Rohdaten / Dataset-Link
```

## Strategische Handlungsempfehlungen
1. **SLA-Nachverhandlung mit Frachtführern:** Fokus auf *First Class* und *Second Class* in **Western Europe** und **Southeast Asia**.
2. **Rabattdeckelung einführen:** Begrenzung der Rabattsätze auf max. **10,14 %**, um Abgleiten in die *Gefahrenzone* zu verhindern.
3. **Priorisierung von P1-Bestellungen:** Nutzung der Drillthrough-Seite zur sofortigen Bearbeitung von Bestellungen mit gleichzeitigem **Verlust und Lieferverzug**.

---
*Autor: Business Intelligence Analyst Abschlussprojekt (Oktober 2026)*
