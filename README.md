# OpenGovData — URA Carpark Tariffs

A public, machine-readable dataset of carpark tariffs published by Singapore's **Urban Redevelopment Authority (URA)**. This repository supports the OpenGovData Android application and other consumers that need access to a periodically refreshed, standardised snapshot of published parking rates.

## Dataset

**[View the latest tariff data](ura-carpark-rates.json)**

The `ura-carpark-rates.json` file contains tariff information for cars, including carpark identifiers, names, charging periods, weekday and weekend/public-holiday rates, and applicable remarks.

Each snapshot includes its source, licence, schema version and `updated_utc` timestamp. The file can be accessed without authentication:

```text
https://raw.githubusercontent.com/FaayizFirros/opengovdata-parking-rates/main/ura-carpark-rates.json
```

Rates are **indicative, not real-time**. Actual charges may differ because of changes in operating conditions, special arrangements or tariff revisions. Always refer to the carpark's current signage or operator for the applicable price.

## Data updates

A GitHub Actions workflow refreshes the dataset on the **first day of each month at 08:20 Singapore time (SGT)**. It can also be run manually by a repository maintainer.

The workflow retrieves the URA `Car_Park_Details` dataset, validates and normalises car tariff records, then publishes the updated JSON. If retrieval or validation fails, the existing published snapshot is retained rather than replaced with incomplete data.

## Data source and attribution

- **Source:** [URA Data Service — Car Park Details](https://eservice.ura.gov.sg/maps/api/)
- **Licence:** [Singapore Open Data Licence / URA data terms](https://www.ura.gov.sg/eservices-info/maps/acceptance-grant-licence/)

Contains information from the Urban Redevelopment Authority (URA). OpenGovData is an independent project and is **not affiliated with or endorsed by URA or the Singapore Government**.

## Maintainer configuration

The scheduled update uses a URA API access key held in the GitHub Actions repository secret **`URA_ACCESS_KEY`**. Credentials and session tokens are used only during the server-side retrieval process and are not included in the published dataset.

The workflow declares `contents: write` permission to commit refreshed snapshots. Repository maintainers should ensure their GitHub Actions settings permit the workflow to write to the repository.

Only the sanitised `ura-carpark-rates.json` output is committed by the update workflow; API credentials must never be committed to source control.
