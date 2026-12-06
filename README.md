# FindMyStage

**Find the right internship. Apply with confidence. Track every step.**

An interactive internship and end-of-studies project (PFE) platform prototype for students and recruiters in Tunisia, developed as a six-person team project at ESEN Manouba (2026–2027).

[![Live demo](https://img.shields.io/badge/Live%20demo-Netlify-168b82)](https://findmystage-esen.netlify.app/) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black) ![Scrum](https://img.shields.io/badge/Methodology-Scrum-0052CC)

## Live demo

**[Explore FindMyStage →](https://findmystage-esen.netlify.app/)**

The French-language interface includes two demonstration workspaces: **Étudiant** and **Recruteur**. Switch roles to explore the complete application lifecycle. No installation or registration is required.

> Educational prototype: offers, profiles and initial applications are demonstration data. Use the provided demo CV rather than uploading personal documents.

## Project overview

Internship seekers often need to browse scattered listings, remember where they applied and follow up manually. Recruiters, meanwhile, need to organize incoming applications and communicate their decisions.

FindMyStage brings these two journeys together in a single interface:

- **Discover:** browse internships by domain and location, including an interactive map of Tunisia.
- **Apply:** read detailed offers, submit a PDF CV and receive a dated confirmation.
- **Track:** consult application status and its history.
- **Recruit:** publish offers, review applications and CVs, update statuses and close offers.

## Main features

| Student workspace | Recruiter workspace |
| --- | --- |
| Search and combined city/domain filters | Publish an internship offer |
| Interactive geographic exploration | Manage the demo company's offers |
| Detailed missions, skills, duration and deadline | Review applications by offer |
| Save favorite offers | Preview and download PDF CVs |
| Apply using a PDF or a sample CV | Update application status |
| Track applications and status history | Close offers while retaining existing applications |

The interface also includes a responsive layout, light and dark themes, a theme-aware favicon inspired by Sidi Bou Saïd, pointer-driven visual effects, keyboard-friendly navigation and a demonstration reset option.

## Agile project management

The project was organized using Scrum and Jira, with initial personas, empathy maps, a problem statement, user stories, acceptance criteria, MoSCoW prioritization and an MVP release.

### Product backlog

| Jira ID | User story | MoSCoW | Sprint 1 points |
| --- | --- | --- | ---: |
| FMS-4 | View internship offer details | Must | 2 |
| FMS-5 | Apply for an internship with a CV | Must | 5 |
| FMS-6 | Track my applications | Must | 3 |
| FMS-7 | Publish an internship offer | Must | 5 |
| FMS-8 | Review applications for an offer | Must | 3 |
| FMS-9 | Update an application status | Must | 3 |
| FMS-10 | Filter internship offers | Should | — |
| FMS-11 | Close an internship offer early | Should | — |

The six Must-have stories form the planned MVP and Sprint 1 scope, totaling **21 story points**. The two Should-have features are available in the prototype but remain outside the planned sprint scope unless the Product Owner approves a change.

### Sprint 1

- **Duration:** two weeks (planned: 29 November–13 December 2026).
- **Goal:** enable students to view internship offers, apply with a CV and track their applications, while recruiters can publish offers and process applications.
- **Workflow:** `To Do → In Progress → Review → Done`.
- **Quality process:** each story is checked against its acceptance criteria by a teammate before being marked Done. Prototype evidence and review results are recorded in Jira.

## Acceptance criteria and demo checklist

These are the expected behaviors to verify during sprint review; this table is not a record of completed tests.

| Ticket | Expected behavior |
| --- | --- |
| FMS-4 | Offer details show missions, skills, duration, location and deadline. |
| FMS-5 | A valid PDF (up to 5 MB) creates one application with dated confirmation; invalid, missing or duplicate submissions and closed offers are blocked. |
| FMS-6 | The student sees their own applications, current statuses and update history. |
| FMS-7 | A complete offer becomes visible in the catalog; missing required information blocks publication. |
| FMS-8 | Recruiters can consult the applications and CVs associated with their demo company's offers. |
| FMS-9 | A status change is recorded with a date and becomes visible in the student workspace in the same browser. |
| FMS-10 | City and domain filters combine correctly; unmatched searches show an empty-state message. |
| FMS-11 | Closing an offer blocks new applications while preserving existing dossiers. |

## Technology stack

| Technology | Role |
| --- | --- |
| HTML5 | Semantic structure, forms and dialogs |
| CSS3 | Responsive design, themes, transitions and animations |
| JavaScript (Vanilla) | Interface rendering, navigation, filtering, validation and recruitment logic |
| SVG | Interactive map, icons and visual identity |
| LocalStorage | Browser-local catalog, application metadata and preferences |
| IndexedDB | Browser-local PDF CV storage |
| GitHub | Source code versioning and documentation |
| Netlify | Public static website hosting |
| Jira | Backlog, MVP, sprint planning and team workflow |

## Run locally

Download the repository using **Code → Download ZIP**, extract it and open `index.html` in a modern browser.

The complete application is contained in one standalone file, with HTML, CSS and JavaScript embedded. No build tools, external database or package installation are needed. The hosted HTTPS demo is recommended for consistent browser storage behavior.

```text
FindMyStage/
├── index.html    # Complete interactive prototype
└── README.md     # Project documentation
```

## Suggested demonstration flow

1. Explore the Tunisia map and combine the location and domain filters.
2. Open an internship offer, read its details and apply using the demo CV.
3. Open the student application tracking page.
4. Switch to the recruiter workspace and review an application for an owned offer.
5. Change its status and return to the student workspace to verify the update.
6. Publish a new offer or close an existing one to demonstrate offer management.

Use an offer owned by the demo recruiter when demonstrating the full student-to-recruiter workflow. All steps should be performed in the same browser and site origin.

## Scope and limitations

FindMyStage is a functional front-end prototype, not a production recruitment service. It simulates student and recruiter roles without real authentication or server-side access control. Data and uploaded PDFs remain in browser-local storage and are not synchronized across devices or users. A public deployment does not create a shared database. Resetting the demo clears local changes.

Potential future improvements include secure authentication, a shared backend and database, server-side access control, real company accounts, notifications and privacy-compliant document handling.

## Academic context

- **Institution:** ESEN Manouba — École Supérieure d'Économie Numérique
- **Module:** Gestion de Projet / Project Management
- **Academic year:** 2026–2027
- **Team:** six students
- **Methodology:** Agile Scrum

Built as an academic team project to demonstrate the journey from user needs and backlog refinement to an interactive prototype and sprint validation.
