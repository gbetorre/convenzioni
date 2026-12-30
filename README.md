### Languages

[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/gbetorre/convenzioni/blob/main/README.md)
[![it](https://img.shields.io/badge/lang-it-yellow.svg)](https://github.com/gbetorre/convenzioni/blob/main/README.it.md)

---

[![GPL-3.0 license](https://img.shields.io/badge/license-GPL-blue)](https://github.com/gbetorre/convenzioni/blob/main/LICENSE)

<div align="center">
  <h3 align="center">COL-GeCo</h3>
  <img src="https://github.com/gbetorre/convenzioni/blob/main/col/src/main/webapp/assets/images/screenshot/gecko.jpg" alt="Logo">
  <p align="center">
    Web application to trace, and manage, the government conventions.
    <br><br>
    <a href="https://github.com/gbetorre/convenzioni"><strong>Explore files »</strong></a>
    <br><br>
    <a href="https://github.com/gbetorre/convenzioni/issues">Report Bug</a>
    ·
    <a href="https://github.com/gbetorre/convenzioni/pulls">Request Feature</a>
    ·
    <a href="https://github.com/gbetorre/convenzioni/blob/main/README.it.md">Need Italian? <img src="https://github.com/gbetorre/rischi/blob/main/web/img/italy.png" alt="IT" width="40" height="40"></a>
  </p>
</div>

# COL-GeC(k)o

The convention management software (COL-GECO) is a modular software that arose from the need, within the public administration, 
to track agreements, framework agreements, investee companies, management boards, and any other type of agreement 
between external parties and the public administration itself.

The goal is to create an organized and constantly updated register: 

1. 🗓️ to obtain a schedule for informing and notifying users about upcoming agreements that are about to expire; 
2. ⏰ to be able to provide monthly summaries and reminders about upcoming deadlines.

## Regarding modularity

![Sample of main interface](col/src/main/webapp/assets/images/screenshot/landing0.27.png)

**_Fig.1 - Landing page, version 0.2_**

The main information domain, which is the subject of the initial development, is related to agreements; nevertheless, 
the software is designed to gradually extending the domain to other entities, which deal with the public administration.

The software is designed in a modular way, so that it can be adapted to any administration interested in adopting an open source schedule.

Moreover, the ways in which the software alerts you to deadlines and summarizes activities can be extended to several modalities:

* ✉️ email 
* 📆 shared calendar 
* 💬 push notifications 
* 📂 periodic summaries automatically uploaded in shared paths 
* ⬇️ downloads on-demand based on user input

and so on...

<!--
# In a nutshell

I ment to achieve 
-->

## 

![Sample of main interface](col/src/main/webapp/assets/images/screenshot/landing0.13.png)

**_Fig.2 - Landing page, version 0.1_**

The software is not ready yet: please, let me cook.

When will be ready, I will release, package or tag

## E-R

![Entity-Relationships diagram](SQL/SchemaER.png)

**_Fig.3 - Entity-Relationships diagram_**

## Physical design

![Physical design](SQL/ModelloFisico.png)

**_Fig.4 - Physical model_**

## Security

To provide a summary security score—which is also useful for audit or NIS 2 compliance purposes—the tool of choice (i.e., the best and most authoritative one) for the COL-GeCo software is the OpenSSF Scorecard (a Linux Foundation/Google project).

This tool automatically analyzes the software’s source code repository against approximately 18 criteria (including the presence of SECURITY.md, the use of Dependabot, branch protection, and known vulnerabilities) and assigns a score from 0 to 10.

Below is the score obtained by the `COL-GeCo` software repository:

[![OpenSSF Scorecard](https://img.shields.io/ossf-scorecard/github.com/gbetorre/convenzioni?label=openssf+scorecard&style=flat)](https://img.shields.io/ossf-scorecard/github.com/gbetorre/convenzioni?label=openssf+scorecard&style=flat)

What does that mean?

Upon activation of NIS 2 compliance, this repository achieved a score of 6.0 out of 10.

A score of 6.0 out of 10 is an excellent starting point.
This assessment is based on the fact that the repository:

* It has already passed the basic “High/Critical” checks: it has an active SECURITY.md file, Dependabot is configured and active, there are no suspicious binary files in the repo, and there are no open critical vulnerabilities.
* Some values are set low by default but can be increased with simple measures (e.g., avoid pushing directly to the main trunk and approve changes only via Pull Requests).

Below are [the details of the “report card” that Scorecard assigned to the `COL-GeCo` software repository](https://scorecard.dev/viewer/?uri=github.com/gbetorre/convenzioni&sort_by=check-score&sort_direction=desc)

# History

* [ [0.5.7] (Mar 11, 2026)](https://github.com/gbetorre/convenzioni/commits/main/?since=2026-03-11&until=2026-03-11) 
  Implemented function to insert an agreement
* [ [0.5.6] (Mar 05, 2026)](https://github.com/gbetorre/convenzioni/commits/main/?since=2026-03-05&until=2026-03-05) 
  Code improvements
* [ [0.5.5] (Feb 09, 2026)](https://github.com/gbetorre/convenzioni/commits/main/?since=2026-02-09&until=2026-02-09) 
  Bugfix
* [ [0.5.4] (Feb 04, 2026)](https://github.com/gbetorre/convenzioni/commits/main/?since=2026-02-04&until=2026-02-04) 
  Presentation improvements of scheduled report sent via e-mail
* [ [0.5.3] (Jan 29, 2026)](https://github.com/gbetorre/convenzioni/commits/main/?since=2026-01-29&until=2026-01-29) 
  Presentation improvements of scheduled report sent via e-mail
* [ [0.5.2] (Jan 28, 2026)](https://github.com/gbetorre/convenzioni/commits/main/?since=2026-01-28&until=2026-01-28) 
  Scheduling of e-mails summarizing deadlines
* [ [0.5.1] (Jan 27, 2026)](https://github.com/gbetorre/convenzioni/commits/main/?since=2026-01-27&until=2026-01-27) 
  Code improvements
* [ [0.5.0] (Jan 26, 2026)](https://github.com/gbetorre/convenzioni/commits/main/?since=2026-01-26&until=2026-01-26) 
  Presentation improvements
* [ [0.4.9] (Jan 13, 2026)](https://github.com/gbetorre/convenzioni/commits/main/?since=2026-01-13&until=2026-01-13) 
  Bugfix
* [ [0.4.8] (Dec 04, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-12-04&until=2025-12-04) 
  Implemented function to modify an agreement
* [ [0.4.7] (Dec 03, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-12-03&until=2025-12-03) 
  Function for modifying an agreement (to be continued)
* [ [0.4.6] (Dec 02, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-12-02&until=2025-12-02) 
  First implementation for modifying an agreement
* [ [0.4.5] (Nov 28, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-11-28&until=2025-11-28)
  Implemented dynamic generation of header links list
* [ [0.4.4] (Nov 26, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-11-26&until=2025-11-26) 
  Implemented controls based on user memberships
* [ [0.4.3] (Nov 25, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-11-25&until=2025-11-25) 
  Implemented dynamic generation of contractors list
* [ [0.4.2] (Nov 24, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-11-24&until=2025-11-24) 
  Downloading and local pointing of residual APIs
* [ [0.4.1] (Nov 20, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-11-20&until=2025-11-20) 
  Presentation improvements
* [ [0.4.0] (Nov 19, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-11-19&until=2025-11-19) 
  Implementation contractor details page
* [ [0.3.9] (Nov 18, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-11-18&until=2025-11-18) 
  Presentation improvements; API update
* [ [0.3.8] (Nov 17, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-11-17&until=2025-11-17) 
  Implemented internal full text search engine
* [ [0.3.7] (Nov 13, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-11-13&until=2025-11-13) 
  Add scopes information
* [ [0.3.6] (Nov 11, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-11-11&until=2025-11-11) 
  Add payment information
* [ [0.3.5] (Nov 05, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-11-05&until=2025-11-05) 
  Implemented dynamic subset of agreements considering all user's memberships
* [ [0.3.4] (Oct 30, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-30&until=2025-10-30) 
  Cookie banner added
* [ [0.3.3] (Oct 29, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-29&until=2025-10-29) 
  Presentation improvements
* [ [0.3.2] (Oct 28, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-28&until=2025-10-28) 
  First implementation messaging feature
* [ [0.3.1] (Oct 15, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-15&until=2025-10-15) 
  Implementation agreements time range extraction
* [ [0.3.0] (Oct 14, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-14&until=2025-10-14) 
  First draft search results page
* [ [0.2.9] (Oct 13, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-13&until=2025-10-13) 
  Bugfix
* [ [0.2.8] (Oct 10, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-10&until=2025-10-10) 
  First implementation of the scheduler
* [ [0.2.7] (Oct 09, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-09&until=2025-10-09) 
  Implementation agreement details page
* [ [0.2.6] (Oct 08, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-08&until=2025-10-08) 
  Implementation assignment contractors to an agreement: show contractors already bound
* [ [0.2.5] (Oct 06, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-06&until=2025-10-06) 
  Implementation assignment contractors to an agreement: db persistence
* [ [0.2.4] (Oct 02, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-02&until=2025-10-02) 
  First draft of the function for assigning contractors under agreement
* [ [0.2.3] (Oct 01, 2025)](https://github.com/gbetorre/convenzioni/commits/main/?since=2025-10-01&until=2025-10-01) 
  Implemented dynamic subset of agreements based on user membership
* [0.2.2] (Sep 30, 2025) Implemented dynamic generation of dropdown lists
* [0.2.1] (Sep 29, 2025) Presentation improvements
* [0.2.0] (Sep 25, 2025) Presentation improvements
* [0.1.9] (Sep 24, 2025) First implementation of assignment contractors to an agreement
* [0.1.8] (Sep 23, 2025) Delegated convention management (viewing, entering, updating and so on) to a new controller component (Command) 
* [0.1.7] (Sep 22, 2025) Bugfix
* [0.1.6] (Sep 18, 2025) Implemented footer
* [0.1.5] (Sep 16, 2025) Implemented post-login welcome back message
* [0.1.4] (Sep 15, 2025) Implemented dynamic agreements list in landing page
* [0.1.3] (Sep 12, 2025) First draft of agreements extraction
* [0.1.2] (Sep 10, 2025) Implement error page
* [0.1.1] (Sep 05, 2025) Implement login
* [0.1.0] (Aug 29, 2025) Add README.it and logo
* [0.0.9] (Aug 28, 2025) Add neumorphism login form
* [0.0.8] (Aug 07, 2025) Bugfix
* [0.0.7] (Aug 06, 2025)
* [0.0.6] (Jul 24, 2025)
* [0.0.5] (Jul 22, 2025)
* [0.0.4] (Jul 21, 2025)
* [0.0.3] (Jul 14, 2025)
* [0.0.2] (Jul 10, 2025)
* [0.0.1] (Jul 02, 2025)
