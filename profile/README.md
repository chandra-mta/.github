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

---

## 🏆 Highlights

**flask-usint**
- Released **v2.5.0** (December 2026), improving logging for database transactions, server-side session handling, and workflow features.
- Rebuilt USINT as a Flask SQLAlchemy app (started March 2025), replacing the older Perl-CGI USINT and the text file database version in Ocat_Flask_App.

## Organization

![MTA Organization Architecture](./MTA_roles.png)
