# Chandra MTA — Monitoring & Trends Analysis

The **Monitoring and Trending Analysis team (MTA)** is part of the **Chandra Operations and Science Support group**.
MTA is focused on maximizing Chandra's scientific output by operating the spacecraft as efficiently as possible.
MTA achieves this by monitoring the quality of Chandra’s engineering and science data, and providing critical evaluations to support 
the Flight Operations, Mission Planning, Calibration, instrumentation teams, and Chandra Uplink Support group overseeing communications with the observers.

Key real-time MTA functions include alerting the operations community of spacecraft anomalies and monitoring space weather conditions.
Meanwhile, long-term data trending and forecasting tracks changes across all the subsystems to uncover any potential future issues.
Some of the trending examples include tracking changes in HRC gain, and tracking thermal trends to inform mission planning limit adjustments.

---

## 🔭 Featured projects

| Project | Function | Maintainers |
|---|---|---|
| [**CSH**](https://github.com/chandra-mta/CSH) | Chandra State of Health: fetches real-time telemetry blobs from MAUDE, tracks comm passes and builds the CSH status pages and MSID plots | [@william-aaron-CFA](https://github.com/william-aaron-CFA) · [@malgosias](https://github.com/malgosias) |
| [**snapshot**](https://github.com/chandra-mta/snapshot) | Real-time display of spacecraft status with alerting capability | [@malgosias](https://github.com/malgosias) · [@william-aaron-CFA](https://github.com/william-aaron-CFA) |
| [**Space_Weather**](https://github.com/chandra-mta/Space_Weather) | Space weather monitoring: ACE, GOES, Kp and the Chandra Radiation Model (CRM), with plots, web pages and radiation alerts | [@william-aaron-CFA](https://github.com/william-aaron-CFA) · [@malgosias](https://github.com/malgosias) |
| [**mta-reports**](https://github.com/chandra-mta/mta-reports) | Python tools for MTA reports, including radiation-interruption reports for science-run shutdowns | [@william-aaron-CFA](https://github.com/william-aaron-CFA) |
| [**flask-usint**](https://github.com/chandra-mta/flask-usint) | Flask SQLAlchemy app for observation revision and user support [USINT sample](https://chandra-mta.github.io/flask-usint/ocatdatapage/index.html), served with Gunicorn | [@william-aaron-CFA](https://github.com/william-aaron-CFA) |
| [**alerts**](https://github.com/chandra-mta/alerts) | Generic MTA alerts package: radiation (`radalerts`) and spacecraft MSID (`satalerts`) triggers and notifications | [@malgosias](https://github.com/malgosias) · [@william-aaron-CFA](https://github.com/william-aaron-CFA) |
| [**CRMFLX**](https://github.com/chandra-mta/CRMFLX) | Cython rewrite of the Fortran Chandra Radiation Model (CRM) | [@william-aaron-CFA](https://github.com/william-aaron-CFA) |
| [**msid_plotting**](https://github.com/chandra-mta/msid_plotting) | Bokeh and MAUDE multivariate MSID plots with limit annotations | [@william-aaron-CFA](https://github.com/william-aaron-CFA) |
| [**Dumps**](https://github.com/chandra-mta/Dumps) | Parsing of dump files and monitoring of abnormal MSID behavior | [@william-aaron-CFA](https://github.com/william-aaron-CFA) |

---

## 🏆 Recent Highlights

### flask-usint
- Released **v2.5.0** , improving logging for database transactions, server-side session handling, and workflow features. ***(December 2026)***
- Rebuilt USINT as a Flask SQLAlchemy app, replacing the older Perl-CGI USINT and the text file database version in Ocat_Flask_App. ***(March 2025-October 2026)***
    - Five releases from [v1.0.0](https://github.com/chandra-mta/flask-usint/releases/tag/v1.0.0) to [v2.5.0](https://github.com/chandra-mta/flask-usint/releases/tag/v2.5.0), including database migration ([#35](https://github.com/chandra-mta/flask-usint/pull/35)), revision archiving ([#59](https://github.com/chandra-mta/flask-usint/pull/59)) and an audit logger ([#70](https://github.com/chandra-mta/flask-usint/pull/70)), deployed under Gunicorn and systemd via [python-server-configs](https://github.com/chandra-mta/python-server-configs/pull/7).

### Space_Weather
- Migrated all pipelines to Ska3 2026 and the skare cron environment. ***(March–April 2026)***
    - (#120–#136)
- Radiation Monitoring Web Resources Refactor. ***(July-September 2025)***
    - (#101–#106)

### CRMFLX
- Ported the Fortran Chandra Radiation Model to a modular Cython package. ***(March-April 2026)***
    - Model loader ([#3](https://github.com/chandra-mta/CRMFLX/pull/3)), region locator ([#7](https://github.com/chandra-mta/CRMFLX/pull/7)) and Kp scaling ([#8](https://github.com/chandra-mta/CRMFLX/pull/8))

### CSH + msid_plotting
- [CSH v2.0.0](https://github.com/chandra-mta/CSH/releases/tag/v2.0.0): real-time telemetry blobs from MAUDE ([#23](https://github.com/chandra-mta/CSH/pull/23)), Ska3 conversion ([#24](https://github.com/chandra-mta/CSH/pull/24)) and new MSID plot subpages ([#31](https://github.com/chandra-mta/CSH/pull/31)). ***(March–April 2026)***
- Plot pages built on the new [msid_plotting](https://github.com/chandra-mta/msid_plotting) package ([v0.4.0](https://github.com/chandra-mta/msid_plotting/releases/tag/v0.4.0)): limit annotations, downsampling, comm checks and Jinja templates. ***(April 2026)***

### Alerts & Monitoring
- Rebuilt fill telemetry dump files ETL pipeline for trending analysis and alert monitors. **(November-December 2026)**
    - [Dumps](https://github.com/chandra-mta/Dumps) parsing and monitoring consolidated into one tested pipeline ([#16](https://github.com/chandra-mta/Dumps/pull/16), [#20](https://github.com/chandra-mta/Dumps/pull/20)).
- Turned the standalone `radalerts` code into one `alerts` package with `radalerts` and `satalerts` subpackages. **(October–November 2025)**
    - New [alerts](https://github.com/chandra-mta/alerts) package unifying radiation (`radalerts`) and spacecraft MSID (`satalerts`) alerting ([#5](https://github.com/chandra-mta/alerts/pull/5), [#7](https://github.com/chandra-mta/alerts/pull/7)).
    - Added a reusable `Alert` class, spacecraft trigger functions (FMT5, PCAD mode) and alert-delay tracking between cron runs.

### mta-reports
- Rewrote radiation-interruption report generators for SCS-107 science-run shutdowns, with ACE and XMM data sets, Jinja-templated pages and a separate page for each event. **(March 2025)**
    - v1.0.0

### Codebase modernization
- Live scripts brought under version control and moved to Python 3.11 ([MTA #39](https://github.com/chandra-mta/MTA/pull/39), [#44](https://github.com/chandra-mta/MTA/pull/44)); crontabs tracked in [cron_tables](https://github.com/chandra-mta/cron_tables).
- 13 legacy repos archived (Perl/IDL USINT, SOH, weekly reports, space weather) in favor of maintained Python replacements.
- [codebase_topology](https://github.com/chandra-mta/codebase_topology): a graph of the MTA codebase dependencies and Ska3 type stubs.

## Organization

![MTA Organization Architecture](./MTA_roles.png)
