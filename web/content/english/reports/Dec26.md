---
title: "Monthly Progress report - December 2026"
meta_title: ""
description: ""
date: 2026-12-29T12:30:00Z
image: "/images/blogs/december.png"
categories: ["Monthly Report"]
author: "Ojas Kataria"
draft: false
---

# Student Web Administrators Monthly Report — December 2026

## Team Members

- Abhiram Tilak (Tech Lead)
- Evan Bijoy (Web + Design Developer)
- Ojas Kataria (System Administrator)
- Rithik Reddy Palla (Web Administrator)
- Ashwin Aravind (Web Administrator - Wordpress and PHP)
- Avani Mandlik (System Administrator)

## Clubs Council Website

### Inventory Management: Merged into the main codebase

- The inventory frontend, the gateway changes and the two new backend services (items and transactions) are now merged into master.
- Both services were also added to the staging and production compose files, and to the deployment hook.

([web](https://code.iiit.ac.in/slc-tech/web/pulls/202), [gateway](https://code.iiit.ac.in/slc-tech/gateway/pulls/11), [services](https://code.iiit.ac.in/slc-tech/services/pulls/128))

![inventory](/images/reports/Dec26/inventory.png)

### SLO Request: Event Report changes

The changes shown in last month's report were finished and merged.

- Two distinct event photos are now required in the event report. They are also embedded in the downloaded report. ([web](https://code.iiit.ac.in/slc-tech/web/pulls/203), [events](https://code.iiit.ac.in/slc-tech/events/pulls/100))
- Mode and Location are now merged in the downloaded report as well. ([web](https://code.iiit.ac.in/slc-tech/web/pulls/204))

![photos](/images/reports/Dec26/photos.png)

### CC and SLO can create draft events

- CC and SLO can now save an event as a draft and submit it later.
- Events created by SLO are approved directly, instead of going through the approval flow again.

([web](https://code.iiit.ac.in/slc-tech/web/pulls/208), [events](https://code.iiit.ac.in/slc-tech/events/pulls/99))

![draft](/images/reports/Dec26/draft.png)

### Event approval timeline was missing

SLO informed us that the event created and last edited data was missing on the website. The approval status timeline was not showing up on the manage event page because the queries were called wrongly. This is fixed. ([web](https://code.iiit.ac.in/slc-tech/web/pulls/205))

![timeline](/images/reports/Dec26/timeline.png)

### Pending count badges in the sidebar

- The sidebar now shows how many events and members are waiting for approval, so CC and SLO don't have to open each page to check.
- The counts come from new lightweight backend queries, instead of loading the full lists.
- The "Pending Members" item is now shown only to CC and SLO.

([web](https://code.iiit.ac.in/slc-tech/web/pulls/210), [events](https://code.iiit.ac.in/slc-tech/events/pulls/101), [members](https://code.iiit.ac.in/slc-tech/members/pulls/31), [transactions](https://code.iiit.ac.in/slc-tech/transactions/pulls/2))

![badges](/images/reports/Dec26/badges.png)

### Unit tests for all backend services

Last month this was listed under ongoing work. All 8 backend services now have unit tests for their queries and mutations, and a Woodpecker workflow to run them on code.iiit.

| Service | Tests |
| --- | --- |
| events | 94 |
| transactions | 44 |
| members | 35 |
| achievements | 23 |
| users | 22 |
| items | 21 |
| clubs | 19 |
| interfaces | 15 |
| **Total** | **273** |

The tests also exposed some existing bugs in the events and members services, such as the members data export failing when filtering past members by year. Fixes for these are ready and under review.

### Email notifications in development mode

Emails are not sent in development. They are now captured and shown as a toast notification, which makes it easier to test features that send emails. ([web](https://code.iiit.ac.in/slc-tech/web/pulls/207), [interfaces](https://code.iiit.ac.in/slc-tech/interfaces/pulls/32))

![toast](/images/reports/Dec26/toast.png)

## Infrastructure

### Automatic dependency updates using Renovate

We integrated the package checker on code.iiit with 17 of our repositories. It opens a pull request whenever a dependency has a new version. The next step is to go through these pull requests and merge them.

![renovate](/images/reports/Dec26/renovate.png)

### Node.js 26 upgrade

- Upgraded the Clubs Council website, gateway, CLC, Cultural, NSS and Tech Team websites to Node.js 26.
- The version used is patched for CVE-2026-143945. The CLC, Cultural, NSS and Tech Team websites were still on Node.js 20, which is end of life.

### Deployment scripts

- Moved the deployment scripts from the services repo to the setup repo.
- Added the check that compares the commits of every repo across local, code.iiit and the servers before deploying. This is the sync tool shown in last month's report.
- Production and staging now always use the locally built images instead of trying to pull them.

### New email for SLO: life@iiit.ac.in

The new email account for SLO communication was created by the IT team, and the details were shared with SLO and us. We plan to use it for automated emails from the Life website.

## IIIT Main site

### Migrating admissions and outreach websites into the main site

As part of decluttering the wordpress websites, Ashwin migrated the following into iiit.ac.in:

| Old website | New page | Shared for review |
| --- | --- | --- |
| pgadmissions.iiit.ac.in | [Postgraduate Admissions](https://www.iiit.ac.in/postgraduate-admissions-2/) | 15th December |
| ugadmissions.iiit.ac.in | [Undergraduate Admissions](https://www.iiit.ac.in/undergraduate-admissions-2/) | 18th December |
| outreach.iiit.ac.in/industryms | [Industry Sponsored Masters](https://www.iiit.ac.in/outreach-industryms-port/) | 23rd December |
| outreach.iiit.ac.in/techforward | [TechForward](https://www.iiit.ac.in/techforward) | 26th December |

The pages are with the IT office for review. The final URLs and redirects will be set up once they are confirmed.

![pgadmissions](/images/reports/Dec26/pgadmissions.png)

![ugadmissions](/images/reports/Dec26/ugadmissions.png)

![industryms](/images/reports/Dec26/industryms.png)

![techforward](/images/reports/Dec26/techforward.png)

### Alumni Awards page

The Alumni Awards page on the main site was showing only a part of the front page. The Alumni office asked for all the tabs to be shown. Ashwin made the change on 26th December and is waiting for their confirmation.

### Issue while creating Media Kit pages

Keerthana was unable to create the Media Kit pages on the main site. We fixed the editor issue in the first week of December. After that, the newly created page was not appearing in the Pages list, which Ashwin was asked to look into.

## Research Center Template Website

Last month we planned a standard template for the research center websites. A working version is now ready, using the Lab for Spatial Informatics website as the sample content. ([centers-lab-template](https://code.iiit.ac.in/slc-tech/centers-lab-template))

Security vulnerabilities have been coming up frequently in WordPress and the other tech stacks used by the lab websites, and maintaining each website independently has become a hassle. With a common template, there is only one codebase to maintain and patch.

- Built using Django, SQLite and React.
- After logging in, an admin can edit the website directly from the browser, without touching any code.
- The website's configuration can be exported as a `manifest.json` file. This lets us update the template across all the labs at once, while each lab keeps its own setup.
- Login is currently separate from CAS and LDAP. We will add support for them if required.

![template-home](/images/reports/Dec26/template-home.png)

### Editing a page

Pages can be added, removed and renamed. Each page is made of sections. The admin can edit, move, hide, duplicate or delete a section, and change its content from the panel on the right.

![template-editor](/images/reports/Dec26/template-editor.png)

New sections can be added from a list of ready-made ones.

![template-sections](/images/reports/Dec26/template-sections.png)

### Managing content

People, publications, projects, news & events, partners and talks are managed from the Content Manager.

![template-content](/images/reports/Dec26/template-content.png)

### Themes

There are 5 theme presets to choose from, and the accent colours can also be changed.

![template-theme](/images/reports/Dec26/template-theme.png)

We have requested a server for center-template.iiit.ac.in, and will deploy it there for review once the server is ready.

## Ongoing Work

- Deploy the research center template to center-template.iiit.ac.in and get it reviewed.
- New development server for the main site: the VM for dev.iiit.ac.in was created on 27th December. We need to set it up for the upcoming wordpress changes.
- Review and merge the fixes for the bugs found by the unit tests.
- Go through the dependency updates opened by Renovate.
- Set up the final URLs and redirects for the migrated admissions and outreach pages.
