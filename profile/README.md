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
- Released **v2.5.0**, improving logging for database transactions, server-side session handling, and workflow features. ***(December 2026)***
    - Release notes: [v2.5.0](https://github.com/chandra-mta/flask-usint/releases/tag/v2.5.0); session rework ([#69](https://github.com/chandra-mta/flask-usint/pull/69)), audit logger ([#70](https://github.com/chandra-mta/flask-usint/pull/70)), session cleanup ([#71](https://github.com/chandra-mta/flask-usint/pull/71)).
- Rebuilt USINT as a Flask SQLAlchemy app, replacing the older Perl-CGI USINT and the text file database version in Ocat_Flask_App. ***(March 2025–October 2026)***
    - Five releases from [v1.0.0](https://github.com/chandra-mta/flask-usint/releases/tag/v1.0.0) to [v2.5.0](https://github.com/chandra-mta/flask-usint/releases/tag/v2.5.0), including database migration ([#35](https://github.com/chandra-mta/flask-usint/pull/35)), revision archiving ([#59](https://github.com/chandra-mta/flask-usint/pull/59)) and an audit logger ([#70](https://github.com/chandra-mta/flask-usint/pull/70)), deployed under Gunicorn and systemd via [python-server-configs](https://github.com/chandra-mta/python-server-configs/pull/7).

### Space_Weather
- Migrated all pipelines to Ska3 2026 and the skare cron environment. ***(January–April 2026)***
    - Ska3 2026 updates: ACE ([#120](https://github.com/chandra-mta/Space_Weather/pull/120)), CRM ([#121](https://github.com/chandra-mta/Space_Weather/pull/121)), GOES ([#122](https://github.com/chandra-mta/Space_Weather/pull/122)), Kp ([#124](https://github.com/chandra-mta/Space_Weather/pull/124)), SOHO ([#125](https://github.com/chandra-mta/Space_Weather/pull/125)).
    - Skare cron tables: Kp ([#130](https://github.com/chandra-mta/Space_Weather/pull/130)), GOES HRC alert ([#131](https://github.com/chandra-mta/Space_Weather/pull/131)), GOES full ([#132](https://github.com/chandra-mta/Space_Weather/pull/132)), ACE alert ([#133](https://github.com/chandra-mta/Space_Weather/pull/133)), ACE full ([#134](https://github.com/chandra-mta/Space_Weather/pull/134)), CRM summary for snapshot ([#135](https://github.com/chandra-mta/Space_Weather/pull/135)), CRM full ([#136](https://github.com/chandra-mta/Space_Weather/pull/136)).
- Radiation Monitoring Web Resources Refactor. ***(August–September 2025)***
    - Repathed URLs and web directories to the consolidated MTA radiation website: XMM ([#101](https://github.com/chandra-mta/Space_Weather/pull/101)), SOHO ([#102](https://github.com/chandra-mta/Space_Weather/pull/102)), GSM ([#103](https://github.com/chandra-mta/Space_Weather/pull/103)), ACIS_Rad ([#104](https://github.com/chandra-mta/Space_Weather/pull/104)), CRM ([#105](https://github.com/chandra-mta/Space_Weather/pull/105)), general ([#106](https://github.com/chandra-mta/Space_Weather/pull/106)), top-level links ([#112](https://github.com/chandra-mta/Space_Weather/pull/112)).
    - Python CRM data products ([#84](https://github.com/chandra-mta/Space_Weather/pull/84)) and a radiation summary using CRMsummary.json ([#114](https://github.com/chandra-mta/Space_Weather/pull/114)).

### CRMFLX
- Ported the Fortran Chandra Radiation Model to a modular Cython package. ***(April–May 2026)***
    - Model loader ([#3](https://github.com/chandra-mta/CRMFLX/pull/3)), region locator ([#7](https://github.com/chandra-mta/CRMFLX/pull/7)) and Kp scaling ([#8](https://github.com/chandra-mta/CRMFLX/pull/8)).

### CSH + msid_plotting
- Released CSH **v2.0.0**, fetching real-time telemetry from MAUDE and adding new MSID plot subpages. ***(August 2024–January 2026)***
    - Release notes: [v2.0.0](https://github.com/chandra-mta/CSH/releases/tag/v2.0.0); MAUDE blob fetching ([#23](https://github.com/chandra-mta/CSH/pull/23)), Ska3 conversion ([#24](https://github.com/chandra-mta/CSH/pull/24)), MSID plot prototype ([#31](https://github.com/chandra-mta/CSH/pull/31)), plot subpages ([#34](https://github.com/chandra-mta/CSH/pull/34)).
- Built the new [msid_plotting](https://github.com/chandra-mta/msid_plotting) Bokeh package that generates the CSH plot pages. ***(November 2025–April 2026)***
    - Releases up to [v0.4.0](https://github.com/chandra-mta/msid_plotting/releases/tag/v0.4.0); limit annotations ([#8](https://github.com/chandra-mta/msid_plotting/pull/8)), downsampling ([#7](https://github.com/chandra-mta/msid_plotting/pull/7)), Jinja templates ([#6](https://github.com/chandra-mta/msid_plotting/pull/6)), comm checks ([#12](https://github.com/chandra-mta/msid_plotting/pull/12)).

### Alerts & Monitoring
- Rebuilt the [Dumps](https://github.com/chandra-mta/Dumps) telemetry dump files ETL pipeline for trending analysis and alert monitors. ***(November–December 2026)***
    - Parsing and monitoring consolidated into one tested pipeline: dump file parsing ([#15](https://github.com/chandra-mta/Dumps/pull/15)), parsing merged into processing ([#16](https://github.com/chandra-mta/Dumps/pull/16)), dumps alert monitor ([#20](https://github.com/chandra-mta/Dumps/pull/20)).
- Development of `alerts` package with `radalerts` and `satalerts` subpackages. ***(October–November 2025)***
    - New [alerts](https://github.com/chandra-mta/alerts) package: `satalerts` subpackage ([#5](https://github.com/chandra-mta/alerts/pull/5)), reusable `Alert` classes ([#7](https://github.com/chandra-mta/alerts/pull/7)), spacecraft trigger functions for FMT5 and PCAD mode ([#10](https://github.com/chandra-mta/alerts/pull/10)), alert-delay tracking between cron runs ([#11](https://github.com/chandra-mta/alerts/pull/11)).

### mta-reports
- Rewrote radiation-interruption report generators for SCS-107 science-run shutdowns, with ACE and XMM data sets, Jinja-templated pages and a separate page for each event. ***(March–August 2025)***
    - Release [v1.0.0](https://github.com/chandra-mta/mta-reports/releases/tag/v1.0.0); alternate ACE data source ([#1](https://github.com/chandra-mta/mta-reports/pull/1)), weekly report brought into version control ([#4](https://github.com/chandra-mta/mta-reports/pull/4)).

### Codebase Modernization
- Brought live MTA scripts under version control and moved them to Python 3.11. ***(February–May 2024)***
    - Python 3.10 library sync ([MTA #39](https://github.com/chandra-mta/MTA/pull/39)), Python 3.11 migration ([MTA #44](https://github.com/chandra-mta/MTA/pull/44)), weekly and monthly reports synced ([MTA #35](https://github.com/chandra-mta/MTA/pull/35), [MTA #37](https://github.com/chandra-mta/MTA/pull/37)).
- Tracked the MTA machine crontabs in version control. ***(September–December 2026)***
    - [cron_tables](https://github.com/chandra-mta/cron_tables): cronjob transitions ([#1](https://github.com/chandra-mta/cron_tables/pull/1)), v2.1 cronjobs ([#2](https://github.com/chandra-mta/cron_tables/pull/2)), firedrill corrections ([#5](https://github.com/chandra-mta/cron_tables/pull/5)).
- Archived 13 legacy repos (Perl/IDL USINT, SOH, weekly reports, space weather) in favor of maintained Python replacements. ***(October 2024–October 2026)***
    - For example, [Usint](https://github.com/chandra-mta/Usint) → [Ocat_Flask_App](https://github.com/chandra-mta/Ocat_Flask_App) → [flask-usint](https://github.com/chandra-mta/flask-usint), and [space_weather_legacy](https://github.com/chandra-mta/space_weather_legacy) → [Space_Weather](https://github.com/chandra-mta/Space_Weather).
- Started mapping the MTA codebase with a dependency graph and Ska3 type stubs. ***(March–May 2026)***
    - [codebase_topology](https://github.com/chandra-mta/codebase_topology): cxotime stub ([#2](https://github.com/chandra-mta/codebase_topology/pull/2)), astropy stub ([#3](https://github.com/chandra-mta/codebase_topology/pull/3)), codegraph prototype ([#4](https://github.com/chandra-mta/codebase_topology/pull/4)).

## Organization

![MTA Organization Architecture](./MTA_roles.png)
