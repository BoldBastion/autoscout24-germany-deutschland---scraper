[Autoscout24 Germany Deutschland   Scraper](https://apify.com/glaswasser/autoscout24-germany-deutschland---scraper?fpr=data)

# Autoscout24 Vehicle Scraper 🚗🔍

A powerful, easy-to-use scraper for real-time vehicle listings on Autoscout24 (Germany). Extracts extensive pricing, technical specs, seller info, and leasing conditions—then delivers clean, structured JSON or CSV for your analytics.

## 🎯 Key Features

- **Full-Stack Data Extraction**: Price (with ratings), brand, model, body type, mileage, fuel, transmission, and more.
- **Seller Intelligence**: Dealer vs. private, address, Google Maps link, geocoordinates (latitude / longitude).
- **Leasing Insights**: Monthly rate, total amount, contract type, mileage allowances, one‑time fees.
- **Smart Filtering**: By brand, location (PLZ or PLZ-city), price range, or custom search URLs.
- **Flexible Output**: Push to Apify dataset or export JSON/CSV.

## 🚀 Getting Started

1. **Input Configuration**

- `countries`: Countries and ISO codes (e.g., {"Germany": "D"})
- `brand (optional)`: Vehicle brand (e.g., "mercedes-benz" or empty for all brands)
- `location (optional)`: Postal code or postal code-city (e.g., "10969" or "10969-berlin")
- `price_to (optional)`: Maximum price in Euro
- `search_urls (optional)`: Custom complete search URLs (overrides other parameters)
- `max_page`, `batch_size`, `delay_min`, `delay_max`, `base_url` (advanced settings, technical only)
2. **Scraping Process**

- **URL Generation**: Dynamic creation of search URLs with brand, location, and price filters
- **Overview Fetch**: Asynchronous querying of list view with retry logic
- **Detail Extraction** per vehicle:

- Price details (including leasing offers)
- Technical specifications (brand, model, year, mileage)
- Seller information (dealer/private)
- Equipment features
- Location address and Google Maps link
- Hash-based duplicate detection
3. **Result Output**

- Pushes results to an Apify dataset or saves as JSON/CSV

## 📊 Overview: Sample Output Preview

| ID | Make | Brand | Model | Price | Price Rating | Mileage | Registration Date | Fuel | Transmission | Body Type | Doors | Seats | Exterior Color | Seller Type | Latitude | Longitude | Listing URL | Scraped Date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Ford | Ford | null | 36780 | Not found | 10 | null | Diesel | Schaltgetriebe | Kastenwagen Hochdach | 4 | 3 | Weiß | Händler | 48.2359933 | 12.5438293 | [Link](https://www.autoscout24.de/angebote/ford-transit-custom-trend-300l1-neues-modell-rfk-diesel-weiss-480d0670-1384-4cfe-94ea-44c8d33fe028) | 2025-07-12 10:36:16 |
| 2 | Ford | Ford | B-Max | 7199 | Sehr guter Preis | 106110 | 2017-09-01 00:00:00 | Benzin | Schaltgetriebe | Van/Kleinbus | 5 | 5 | Grau | Händler | 49.4542094 | 12.4095743 | [Link](https://www.autoscout24.de/angebote/ford-b-max-titanium-1-0-ecoboost-navi-shz-pdc-benzin-grau-3fbcaaf9-b6b9-43c6-af5a-d501e7147993) | 2025-07-12 10:36:20 |
| 3 | Ford | Ford | Tourneo Custom | 55555 | Keine Angabe | 50830 | 2020-11-01 00:00:00 | Diesel | Schaltgetriebe | Van/Kleinbus | 5 | 8 | Grau | Händler | 49.4542094 | 12.4095743 | [Link](https://www.autoscout24.de/angebote/ford-tourneo-custom-320-l2-titanium-x-motor-neu-camper-diesel-grau-3ae6986e-a48b-4888-8ce8-1bf8fdf99da5) | 2025-07-12 10:36:22 |

## 🔧 Detailed Fields

1. **Basic**: `brand`, `manufacturer`, `model`, `price`, `price_rating`, `mileage_km`, `first_registration`
2. **Specs**: `body_type`, `doors`, `seats`, `displacement_ccm`, `power_ps`, `power_kw`, `fuel_consumption`, `co2_emissions`
3. **Seller**: `seller_type`, `is_dealer`, `is_private`, `address`, `maps_link`, `latitude`, `longitude`
4. **Leasing**: `leasing_monthly`, `leasing_total`, `leasing_contract_type`, `leasing_mileage`, `down_payment`, `transfer_costs`, `registration_costs`, `total_one_time_costs`
5. **Extras**: `ausstattung_liste` (equipment list), comfort/media/safety features

---

## 💼 Use Cases

- **Price Monitoring**: Track price fluctuations by brand or region
- **New Listing Alerts**: Detect fresh offers in target areas
- **Market Analysis**: Benchmark models across locations and price segments

## Support

- 🐞 Report issues and request features, I am happy about ANY kind of constructive feedback!
- 📊 ETL & dashboard support, contact me (e.g., Looker Studio, BigQuery)

---

**Developed with ❤️ by glaswasser**

# DEUTSCHE VERSION

# Autoscout24 Fahrzeug-Scraper 🚗🔍

Ein leistungsstarker, einfach zu bedienender Scraper für Echtzeit-Fahrzeugangebote auf Autoscout24 (Deutschland). Extrahiert umfangreiche Preisinformationen, technische Daten, Verkäuferinfos und Leasingkonditionen – und liefert anschließend saubere, strukturierte JSON- oder CSV-Dateien für deine Analysen.

## 🎯 Wichtige Funktionen

- **Full-Stack-Datenerfassung**: Preis (inkl. Bewertungen), Marke, Modell, Karosserieform, Kilometerstand, Kraftstoffart, Getriebe und mehr.
- **Verkäufer-Intelligenz**: Händler vs. Privat, Adresse, Google-Maps-Link, Geokoordinaten (Breiten- / Längengrad).
- **Leasing-Einblicke**: Monatliche Rate, Gesamtsumme, Vertragsart, Kilometerbegrenzungen, einmalige Gebühren.
- **Intelligente Filterung**: Nach Marke, Standort (PLZ oder PLZ-Stadt), Preisbereich oder eigenen Such-URLs.
- **Flexibler Output**: Export ins Apify-Dataset oder als JSON/CSV.

## 🚀 Schnellstart

1. **Input-Konfiguration**

- `countries`: Länder und ISO-Codes (z. B. {"Germany": "D"})
- `brand (optional)`: Fahrzeugmarke (z. B. „mercedes-benz“ oder leer für alle Marken)
- `location (optional)`: Postleitzahl oder Postleitzahl-Stadt (z. B. „10969“ oder „10969-berlin“)
- `price_to (optional)`: Maximaler Preis in Euro
- `search_urls (optional)`: Eigene vollständige Such-URLs (überschreiben andere Parameter)
- `max_page`, `batch_size`, `delay_min`, `delay_max`, `base_url` (erweiterte Einstellungen, technisch)
2. **Scraping-Prozess**

- **URL-Generierung**: Dynamische Erstellung von Such-URLs mit Marken-, Standort- und Preisfiltern
- **Übersichts-Abruf**: Asynchrone Abfrage der Listenansicht mit Retry-Logik
- **Detail-Extraktion** pro Fahrzeug:

- Preisinformationen (inkl. Leasing-Angeboten)
- Technische Daten (Marke, Modell, Baujahr, Kilometerstand)
- Verkäuferinformationen (Händler/Privat)
- Ausstattungsmerkmale
- Standortadresse und Google-Maps-Link
- Hash-basierte Dublettenerkennung
3. **Ergebnis-Output**

- Ergebnisse werden ins Apify-Dataset geschrieben oder als JSON/CSV gespeichert

## 📊 Übersicht: Beispiel-Output-Vorschau

| ID | Hersteller | Marke | Modell | Preis | Preisbewertung | Kilometerstand | Erstzulassung | Kraftstoff | Getriebe | Karosserieform | Türen | Sitze | Außenfarbe | Verkäuferart | Breitengrad | Längengrad | Angebots-URL | Scraping-Datum |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Ford | Ford | null | 36780 | Nicht gefunden | 10 | null | Diesel | Schaltgetriebe | Kastenwagen Hochdach | 4 | 3 | Weiß | Händler | 48.2359933 | 12.5438293 | [Link](https://www.autoscout24.de/angebote/ford-transit-custom-trend-300l1-neues-modell-rfk-diesel-weiss-480d0670-1384-4cfe-94ea-44c8d33fe028) | 2025-07-12 10:36:16 |
| 2 | Ford | Ford | B-Max | 7199 | Sehr guter Preis | 106110 | 2017-09-01 00:00:00 | Benzin | Schaltgetriebe | Van/Kleinbus | 5 | 5 | Grau | Händler | 49.4542094 | 12.4095743 | [Link](https://www.autoscout24.de/angebote/ford-b-max-titanium-1-0-ecoboost-navi-shz-pdc-benzin-grau-3fbcaaf9-b6b9-43c6-af5a-d501e7147993) | 2025-07-12 10:36:20 |
| 3 | Ford | Ford | Tourneo Custom | 55555 | Keine Angabe | 50830 | 2020-11-01 00:00:00 | Diesel | Schaltgetriebe | Van/Kleinbus | 5 | 8 | Grau | Händler | 49.4542094 | 12.4095743 | [Link](https://www.autoscout24.de/angebote/ford-tourneo-custom-320-l2-titanium-x-motor-neu-camper-diesel-grau-3ae6986e-a48b-4888-8ce8-1bf8fdf99da5) | 2025-07-12 10:36:22 |

## 🔧 Detaillierte Felder

1. **Basis**: `brand`, `manufacturer`, `model`, `price`, `price_rating`, `mileage_km`, `first_registration`
2. **Technik**: `body_type`, `doors`, `seats`, `displacement_ccm`, `power_ps`, `power_kw`, `fuel_consumption`, `co2_emissions`
3. **Verkäufer**: `seller_type`, `is_dealer`, `is_private`, `address`, `maps_link`, `latitude`, `longitude`
4. **Leasing**: `leasing_monthly`, `leasing_total`, `leasing_contract_type`, `leasing_mileage`, `down_payment`, `transfer_costs`, `registration_costs`, `total_one_time_costs`
5. **Extras**: `ausstattung_liste` (Ausstattungsliste), Komfort-/Multimedia-/Sicherheitsmerkmale

---

## 💼 Anwendungsfälle

- **Preisüberwachung**: Preisentwicklungen nach Marke oder Region verfolgen
- **Neue Angebote erkennen**: Frisch eingestellte Fahrzeuge in Zielregionen entdecken
- **Marktanalyse**: Modelle standort- und preissegmentübergreifend vergleichen

## Support

- 🐞 Melde Bugs und wünsche neue Funktionen – ich freue mich über jede Art von konstruktivem Feedback!
- 📊 Unterstützung bei ETL & Dashboards – gerne kontaktieren (z. B. Looker Studio, BigQuery)

---

**Entwickelt mit ❤️ von glaswasser**