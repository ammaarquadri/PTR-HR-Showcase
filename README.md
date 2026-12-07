<div align="center">

<img src="assets/logo.svg" alt="PTR logo" width="92" />

# PTR — People Talent Recruitment
### HR Management System

[![Animated project title](https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=25&pause=1500&color=22D3EE&center=true&vCenter=true&width=650&lines=Where+Technology+Meets+Talent.;Connecting+Talent.+Simplifying+Recruitment.;From+Concept+to+Cloud.)](https://ptr-hr-website.ammaarquadri7.workers.dev/)

**Full-Stack Web Development Major Project · Skills Development Hub · 2026**

![Project](https://img.shields.io/badge/Project-Full--Stack-2563EB?style=for-the-badge&labelColor=0B1220)
![Release](https://img.shields.io/badge/Release-December%202026-22D3EE?style=for-the-badge&labelColor=0B1220)
![Showcase](https://img.shields.io/badge/Repository-Public%20Showcase-8B5CF6?style=for-the-badge&logo=github&labelColor=0B1220)

[![Live project](https://img.shields.io/badge/Explore-Live%20Website-2563EB?style=for-the-badge&logo=cloudflare&logoColor=white&labelColor=0B1220)](https://ptr-hr-website.ammaarquadri7.workers.dev/)
[![Wake backend](https://img.shields.io/badge/Render-Wake%20Backend-059669?style=for-the-badge&logo=render&logoColor=white&labelColor=0B1220)](https://ptr-hr-backend.onrender.com/api/health)
[![Presentation](https://img.shields.io/badge/Presentation-20%20Slides-8B5CF6?style=for-the-badge&labelColor=0B1220)](Docx/PTR_HR_Management_Major_Project_Ammaar_Quadri.pdf)

**[Overview](#overview) · [Features](#features) · [Technology](#technology-stack) · [Architecture](#system-architecture) · [Gallery](#product-gallery) · [Presentation](#presentation) · [Developer](#developer)**

<br />

<img src="Screenshots/01_Homepage.png" alt="Live PTR recruitment website homepage" width="100%" />

</div>

> **Public project showcase.** PTR is an educational recruitment-focused full-stack application. The underlying source code, operational configurations and private records are not distributed here. The listed position categories demonstrate the application workflow; they are not a guarantee of active employment vacancies. Please do not submit real personal information or resumes for demonstration purposes.

---

## Overview

PTR connects a public candidate application experience with an authenticated recruiter workspace. Instead of managing scattered resumes and applicant information manually, the platform brings submissions, structured records, status tracking and resume access into one coordinated workflow.

<table>
<tr>
<td align="center" width="33%"><h1>3</h1><b>Integrated application components</b></td>
<td align="center" width="33%"><h1>2</h1><b>Frontend deployments</b></td>
<td align="center" width="33%"><h1>1</h1><b>Shared REST API</b></td>
</tr>
</table>

### Problem → Solution

| Traditional workflow | PTR approach |
|---|---|
| Resumes scattered across messages and emails | Direct application form and centralized records |
| Manual collection of applicant information | Structured form with client and server validation |
| Difficulty locating applications | Search and recruitment status filters |
| Inconsistent application tracking | Pending, shortlisted and rejected statuses |
| Repetitive candidate communication | Phone, email, LinkedIn and GitHub shortcuts |
| Unorganized document handling | Private resume storage and temporary access links |

## Features

### 🌐 Candidate website

- Responsive public recruitment website with Home, About, Careers, Registration, Contact and submission confirmation pages.
- Direct application without a candidate account.
- Structured professional information, role selection and resume upload.
- LinkedIn profile and optional GitHub profile integration.
- PDF, DOC and DOCX resume support, with a 5 MB maximum.
- Input validation, duplicate application handling and submission feedback.

### 🔐 Recruiter workspace

- Administrator sign-in and server-enforced authorization.
- Dashboard counts and recent application overview.
- Search by candidate name, email or position; filter by recruitment status.
- Individual profiles and status updates: pending, shortlisted or rejected.
- Quick contact links and resume viewing/downloading through temporary signed links.
- Responsive layout and consistent PTR branding.

The recruiter portal is intentionally restricted. This repository does not provide public recruiter credentials or an administrator login link.

## Technology stack

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-0B1220?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-0B1220?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-0B1220?style=for-the-badge&logo=supabase&logoColor=3FCF8E)

![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Render](https://img.shields.io/badge/Render-0B1220?style=for-the-badge&logo=render&logoColor=46E3B7)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

| Layer | Technology | Responsibility |
|---|---|---|
| Public frontend | HTML5, CSS3, vanilla JavaScript | Recruitment pages and application form |
| Recruiter frontend | React, Vite, React Router, Lucide React | Component-based authenticated workspace |
| Backend | Node.js, Express, REST API | Validation, authorization and application operations |
| Data | Supabase PostgreSQL | Structured candidate records and integrity constraints |
| Authentication | Supabase Auth, JWT | Identity and backend token verification |
| Documents | Supabase Storage | Private resume files and temporary access |
| Frontend hosting | Cloudflare Workers Static Assets, Wrangler | Static site and compiled React application |
| Backend hosting | Render | Hosted Express web service |
| Development | VS Code, npm, Git, GitHub, DevTools | Development, builds, version control and delivery |

## System architecture

The two frontends share one Express backend. Candidate applications pass through the API; the recruiter dashboard obtains an authentication session through Supabase Auth before calling protected API operations.

```mermaid
flowchart TD
    C[Candidate browser] --> W[Public recruitment website]
    R[Recruiter browser] --> D[React recruiter dashboard]
    W -->|Application and resume| API[Express REST API on Render]
    D -->|Sign in| AUTH[Supabase Auth]
    AUTH -->|Access token| D
    D -->|Protected API requests| API
    API -->|Verify identity and authorization| AUTH
    API -->|Structured records| DB[(PostgreSQL)]
    API -->|Resume documents| S[Private object storage]
    classDef ui fill:#10253d,stroke:#22d3ee,color:#f1f5f9;
    classDef api fill:#172554,stroke:#60a5fa,color:#f1f5f9;
    classDef data fill:#10382e,stroke:#34d399,color:#f1f5f9;
    class W,D ui;
    class API api;
    class AUTH,DB,S data;
```

Both frontend applications are hosted through **Cloudflare Workers Static Assets**. PostgreSQL, authentication and file storage are provided by Supabase, not by Render or GitHub.

### Application workflow

```mermaid
flowchart LR
    A[Application form] --> B[Validation]
    B --> C[Backend API]
    C --> D[Private upload and record save]
    D --> E[Confirmation]
    E --> F[Recruiter review]
    F --> G[Recruitment decision]
```

## Product gallery

The following visuals show the actual deployed interface. Recruiter management images are flattened excerpts from the redacted final presentation; no live candidate records are distributed here.

### Public recruitment experience

| Homepage features | About PTR |
|---|---|
| [<img src="Screenshots/02_Homepage_Features.png" alt="Homepage features" width="100%" />](Screenshots/02_Homepage_Features.png) | [<img src="Screenshots/03_About_Us.png" alt="About PTR" width="100%" />](Screenshots/03_About_Us.png) |
| **Career opportunities** | **Candidate application form** |
| [<img src="Screenshots/04_Career_Opportunities.png" alt="Career opportunities" width="100%" />](Screenshots/04_Career_Opportunities.png) | [<img src="Screenshots/05_Candidate_Registration.png" alt="Candidate registration" width="100%" />](Screenshots/05_Candidate_Registration.png) |

<details>
<summary><b>View successful application confirmation</b></summary>
<br />
<img src="Screenshots/07_Application_Success.png" alt="Application submitted confirmation" width="100%" />
</details>

### Recruiter experience

<details>
<summary><b>View recruiter login interface</b></summary>
<br />
<img src="Screenshots/10_Recruiter_Login.png" alt="Recruiter sign-in interface without credentials" width="100%" />
</details>

<img src="Screenshots/11_Dashboard_Overview_Redacted.png" alt="Redacted presentation excerpt showing the recruiter dashboard and operational application counts" width="100%" />

<details>
<summary><b>Explore candidate search, filtering and review</b></summary>
<br />
<img src="Screenshots/12_Candidate_Management_Redacted.png" alt="Redacted candidate management presentation excerpt" width="100%" />
<img src="Screenshots/15_Candidate_Review_Redacted.png" alt="Redacted candidate review and status management presentation excerpt" width="100%" />
</details>

### Mobile responsiveness

<div align="center">
<table>
<tr>
<td align="center" width="33%"><b>Homepage</b></td>
<td align="center" width="33%"><b>Registration</b></td>
<td align="center" width="33%"><b>Recruiter dashboard</b></td>
</tr>
<tr>
<td><img src="Screenshots/18_Mobile_Homepage.png" alt="Mobile homepage" width="100%" /></td>
<td><img src="Screenshots/19_Mobile_Registration.png" alt="Mobile registration" width="100%" /></td>
<td><img src="Screenshots/20_Mobile_Dashboard.png" alt="Mobile dashboard statistics" width="100%" /></td>
</tr>
</table>
</div>

### Brand identity

PTR uses a consistent midnight navy and blue design, a custom SVG favicon and a CSS-only animated blue flame developer signature with reduced-motion support. The image below captures one moment of the live animation.

<div align="center">
<img src="Screenshots/09_Developer_Signature.png" alt="Animated blue flame developer signature, captured as a still image" width="340" />
</div>

[Browse the screenshot library](Screenshots/)

## Security and data handling

| Area | Implemented design |
|---|---|
| Authentication | Supabase Auth and backend verification of administrator access |
| API protection | CORS, Helmet headers, rate limiting and honeypot protection |
| Validation | Client and server input checks, file size and file-content checks |
| Data integrity | Database constraints and duplicate submission prevention |
| Database access | Row Level Security with restricted direct access |
| Resume handling | Private storage and short-lived signed links |
| Configuration | Sensitive credentials separated from application source |

These are implemented controls, not a claim of comprehensive penetration testing, enterprise certification or complete security. Additional privacy, retention and operational controls are needed before wider real-world recruitment use.

## Cloud deployment

```mermaid
flowchart TD
    G[Git and GitHub] -->|Frontend deployments| CF[Cloudflare Workers Static Assets]
    G -->|Backend deployment| RE[Render Express service]
    CF -->|Runtime API requests| RE
    RE -->|Database and storage operations| SB[Supabase Cloud]
    CF -->|Recruiter authentication| SB
```

| Service | Role |
|---|---|
| Cloudflare | Public website and recruiter dashboard hosting |
| Render | Node.js / Express backend hosting |
| Supabase | PostgreSQL, authentication and private file storage |
| GitHub | Version control and deployment integration |

### Explore the live project

1. [Wake up the backend](https://ptr-hr-backend.onrender.com/api/health) and check for a response containing `status: ok`.
2. [Open the candidate website](https://ptr-hr-website.ammaarquadri7.workers.dev/) and explore the interface and career categories.
3. [View the presentation](Docx/PTR_HR_Management_Major_Project_Ammaar_Quadri.pdf) to understand the complete recruiter workflow.

> [!NOTE]
> The project uses free-tier cloud services. Render can cold-start after inactivity, and Supabase projects may pause after insufficient activity. A successful health response confirms that the Express service responds, not that the database or storage is available. The links are not a real-time uptime guarantee.

## Development journey

The project was developed in 13 phases, from planning and initialization through frontend development, backend setup, Supabase integration, React dashboard development, authentication, testing, deployment and SEO refinement.

| Engineering challenge | Implemented approach |
|---|---|
| Different needs of candidates and recruiters | Hybrid frontend architecture with one shared API |
| Secure resume handling | Upload validation and private object storage |
| Duplicate submissions | Application checks and database uniqueness constraints |
| Protected recruiter actions | Verified authentication and backend authorization |
| Cloud integration | Separate frontend, backend and data services |
| Consistent branding | Shared visual identity, custom favicon and CSS animation |

### Project status

- Application developed and deployed; live functional and branding checks reported successful by the developer.
- React production build completed successfully during the final branding release.
- SEO metadata, robots.txt and sitemap.xml implemented; Google indexing has not yet been confirmed.
- Future improvements: candidate-list pagination and stronger privacy and operational controls for wider use.

PTR is not an AI-powered hiring tool or an employee payroll/attendance system. Its scope is recruitment and candidate management.

## Presentation

The 20-slide project presentation covers the problem, objectives, technology stack, architecture, public website, recruiter dashboard, security, deployment, development journey and acknowledgements.

<div align="center">

[![View presentation](https://img.shields.io/badge/VIEW%20PROJECT-PRESENTATION%20PDF-2563EB?style=for-the-badge&labelColor=0B1220)](Docx/PTR_HR_Management_Major_Project_Ammaar_Quadri.pdf)

[Open the 20-slide PDF](Docx/PTR_HR_Management_Major_Project_Ammaar_Quadri.pdf)

</div>

## Repository scope

```text
PTR-HR-Showcase/
├── README.md
├── assets/         # PTR brand asset
├── Screenshots/    # Selected product visuals and redacted slide excerpts
└── Docx/           # Public presentation PDF
```

This is a documentation-only showcase. Application source code, private technical handbooks, credentials, internal cloud screenshots and candidate resumes are intentionally excluded. Public visibility does not imply an open-source license for the underlying application.

## Acknowledgements

Special thanks to **Tajamul Sir**, **Jaweed Sir** and **Skills Development Hub** for their guidance, encouragement and support throughout the learning and project development journey.

---

## Developer

<div align="center">

[![Developer signature](https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=28&pause=1800&color=A3DFFF&center=true&vCenter=true&width=500&lines=Ammaar+Quadri;From+Concept+to+Cloud.)](https://www.linkedin.com/in/ammaarquadri/)

**Designed, developed and deployed by Ammaar Quadri**

Web Development Major Project · Skills Development Hub

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ammaar%20Quadri-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0B1220)](https://www.linkedin.com/in/ammaarquadri/)
[![GitHub](https://img.shields.io/badge/GitHub-ammaarquadri-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ammaarquadri)

*Where Technology Meets Talent.*

</div>
