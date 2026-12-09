<!-- README.md (GitHub profile repo: himanshusachan2507/himanshusachan2507) -->

<!-- ============================ PROFILE HERO ============================ -->
<p align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:14294A,100:2855B2&height=145&section=header&text=Himanshu%20Sachan&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Full-Stack%20Developer%20%7C%20Backend%20APIs%20%7C%20Applied%20AI&descAlignY=58&descSize=14"
    width="100%"
    alt="Himanshu Sachan — Full-Stack Developer, Backend APIs and Applied AI"
  />
</p>

<h1 align="center">Himanshu Sachan</h1>

<p align="center">
  <strong>Full-Stack Software Developer</strong>
  <br />
  React &amp; TypeScript · Node.js &amp; REST APIs · SQL &amp; Applied AI
</p>

<p align="center">
  <a
    href="https://himanshusachan.netlify.app/"
  >
    <img
    src="https://img.shields.io/badge/PORTFOLIO-himanshusachan.netlify.app-00C7B7?style=for-the-badge"
    alt="Portfolio"
  />
  </a>
  <a
    href="https://devforge-ai.netlify.app/"
  >
    <img
    src="https://img.shields.io/badge/DEVFORGE%20AI-Live%20App-2855B2?style=for-the-badge"
    alt="DevForge AI"
  />
  </a>
</p>

<p align="center">
  <a
    href="https://www.linkedin.com/in/himanshu-sachan7267"
  >
    <img
    src="https://img.shields.io/badge/LINKEDIN-Connect-0A66C2?style=for-the-badge"
    alt="LinkedIn"
  />
  </a>
  <a
    href="mailto:ashusingh7355@gmail.com"
  >
    <img
    src="https://img.shields.io/badge/EMAIL-ashusingh7355%40gmail.com-EA4335?style=for-the-badge"
    alt="Email"
  />
  </a>
  <a
    href="https://github.com/himanshusachan2507"
  >
    <img
    src="https://img.shields.io/badge/GITHUB-himanshusachan2507-181717?style=for-the-badge"
    alt="GitHub"
  />
  </a>
</p>

---

<p align="center">
  <strong>Noida, India</strong>
  &nbsp;·&nbsp;
  <strong>Software Developer at Synaptic Technologies</strong>
  &nbsp;·&nbsp;
  <strong>MCA, 2023</strong>
</p>

<p align="center">
  <a
    href="#production-experience"
  >Experience</a>
  &nbsp;·&nbsp;
  <a
    href="#flagship-project-devforge-ai"
  >DevForge AI</a>
  &nbsp;·&nbsp;
  <a
    href="#tech-stack"
  >Tech Stack</a>
  &nbsp;·&nbsp;
  <a
    href="#featured-projects"
  >Projects</a>
  &nbsp;·&nbsp;
  <a
    href="#lets-work-together"
  >Contact</a>
</p>

| Frontend | Backend | Data and AI |
| :--- | :--- | :--- |
| React, TypeScript, responsive interfaces | Node.js, Express.js, NestJS, REST APIs | MySQL, PostgreSQL, pgvector, RAG |

---

## Selected Work

| Project | What it demonstrates | Link |
| :--- | :--- | :--- |
| **DevForge AI** | React streaming UI, background jobs, vector search, and role-based access | [Launch app](https://devforge-ai.netlify.app/) |
| **AFH Connection** | Production debugging, AJAX updates, and PHP/jQuery maintenance | [Visit platform](https://afhconnection.com/) |
| **Personal Portfolio** | Project demos, an AI assistant, real-time stranger chat, and service booking | [View portfolio](https://himanshusachan.netlify.app/) |

---

## About Me

> **Full-Stack Software Developer · Noida, India**  
> React and TypeScript on the frontend, Node.js and SQL on the backend, and applied AI where it helps users.

I build and maintain production web workflows, design REST APIs, tune database queries, and turn product requirements into features people can use. On DevForge AI, I work across the chat interface, repository indexing, and AI retrieval pipeline.

- Backend-Focused Full Stack Developer
- Building scalable and secure web applications
- Interested in System Design and Architecture
- Focused on Performance Optimization
- Authentication, APIs and Admin Systems
- Clean Code and Modern Development Practices

---

## Production Experience

**Software Developer · Synaptic Technologies Pvt Ltd**  
Noida, India

| Production work | Contribution |
| :--- | :--- |
| **API development** | Node.js, Express.js and Java CRUD workflows |
| **Access control** | Session authentication and server-side role checks |
| **Database work** | MySQL schema design, parameterized queries and composite indexes |
| **AFH workflows** | Fixed medication-order deletion and updated saved fields in the UI without a full reload |

- Build REST API and CRUD workflows with Node.js, Express.js, and Java.
- Implement session-based authentication and role-based access control for admin and employee workflows.
- Work with MySQL schema design, parameterized SQL queries, and composite indexes.
- Maintain [Adult Family Home Connection](https://afhconnection.com/) workflows. Fixed the PRN medication deletion flow and refreshed saved Home Info edits and fire extinguisher deletions without full page reloads using PHP, jQuery, and AJAX.

---

## Flagship Project: DevForge AI

<p align="center">
  <a
    href="https://devforge-ai.netlify.app/"
  >
    <img
      src="https://img.shields.io/badge/OPEN%20DEVFORGE%20AI-Live%20Now-2855B2?style=for-the-badge"
      alt="Open DevForge AI"
    />
  </a>
</p>

DevForge AI is a deployed codebase assistant that lets users connect a GitHub repository and ask questions about its source code. It streams answers with file citations using **retrieval-augmented generation (RAG)**.

| Area | Implementation |
| --- | --- |
| **Frontend** | Responsive React and TypeScript chat UI with streamed answers, file citations, and response cancellation |
| **Indexing** | NestJS and BullMQ background jobs with up to 50 texts per Gemini embedding request |
| **Retrieval** | PostgreSQL and pgvector for vector search, with Prisma behind the Repository pattern |
| **Delivery and access** | Server-Sent Events (SSE), team permissions, token quotas, and API rate limits |

**Request flow:** GitHub repository → BullMQ indexing → Gemini embeddings → pgvector search → source-cited streaming answer.

<details>
<summary><strong>DevForge AI implementation notes</strong></summary>

### Repository indexing

BullMQ processes indexing in the background. Gemini embedding requests batch up to 50 texts, and PostgreSQL with pgvector stores vectors for retrieval.

### Source-grounded chat

The backend retrieves relevant code for each question and streams the answer over Server-Sent Events. The React interface displays file citations and lets the user cancel the response.

### Application boundaries

NestJS separates routes, business logic and repository access. Prisma calls live in the repository layer. Organization-level permissions, token quotas and rate limits govern access to chat.

</details>

### DevForge AI end-to-end flow

```mermaid
flowchart LR
    Repo["GitHub repository"] --> Index["BullMQ indexing"]
    Index --> Vectors["Gemini embeddings and pgvector"]
    Vectors --> Retrieval["Relevant source files"]
    Retrieval --> Chat["React chat with citations"]
```

### Cross-platform access

The same responsive web app is available on Windows, Android, and iOS.

<table align="center">
  <tr>
    <th align="center">
      Windows
    </th>
    <th align="center">
      Android
    </th>
    <th align="center">
      iOS
    </th>
    <th align="center">
      Mobile Responsive
    </th>
  </tr>
  <tr>
    <td align="center">
      Desktop web app
    </td>
    <td align="center">
      Mobile web app
    </td>
    <td align="center">
      Mobile web app
    </td>
    <td align="center">
      Responsive layouts
    </td>
  </tr>
</table>

<p align="center">
  <img
    src="https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge"
    alt="Platform · Windows"
  />
  <img
    src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge"
    alt="Platform · Android"
  />
  <img
    src="https://img.shields.io/badge/Platform-iOS-000000?style=for-the-badge"
    alt="Platform · iOS"
  />
  <img
    src="https://img.shields.io/badge/Design-Fully%20Responsive-7C3AED?style=for-the-badge"
    alt="Design · Fully Responsive"
  />
</p>

**Live:** [devforge-ai.netlify.app](https://devforge-ai.netlify.app/)

---

## Tech Stack

### Backend Development
<p>
  <img
    src="https://skillicons.dev/icons?i=java,spring,nodejs,express,nestjs,php&theme=dark"
    alt="Backend"
  />
</p>

### Frontend Development
<p>
  <img
    src="https://skillicons.dev/icons?i=html5,css3,js,bootstrap,react,ts,nextjs,tailwind&theme=dark"
    alt="Frontend"
  />
</p>

**Frontend:** JavaScript (ES6+), TypeScript, React, Next.js, Tailwind CSS, Bootstrap, HTML, and CSS.

### Database Systems
<p>
  <img
    src="https://skillicons.dev/icons?i=mysql,mongodb,redis,postgres,prisma&theme=dark"
    alt="Database"
  />
</p>

**Data and search:** MySQL, PostgreSQL, Prisma ORM, pgvector, Redis, and MongoDB (basic hands-on).

### Applied AI and Background Jobs

**Gemini API · Groq API · RAG · Vector embeddings · BullMQ · Server-Sent Events**

### Tools and Technologies
<p>
  <img
    src="https://skillicons.dev/icons?i=git,github,vscode,postman,netlify&theme=dark"
    alt="Tools"
  />
</p>

---

**Deployment and testing:** GitHub-triggered deployments to Render and Netlify, with Postman for API testing.

---

## What I Build

<table>
  <tr>
    <td align="center">
      <b>Scalable Backend Systems</b>
    </td>
    <td align="center">
      <b>RESTful APIs</b>
    </td>
    <td align="center">
      <b>Full Stack Web Applications</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <b>Secure Authentication Systems</b>
    </td>
    <td align="center">
      <b>Admin Dashboards</b>
    </td>
    <td align="center">
      <b>Database-Driven Platforms</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <b>Modern Responsive UI</b>
    </td>
    <td align="center" colspan="2">
      <b>Cross-Platform Web Apps (Windows, Android, iOS)</b>
    </td>
  </tr>
</table>

---

## Featured Projects

### DevForge AI

A GitHub codebase assistant that indexes repositories and streams answers with file citations.

**Stack:** React · TypeScript · NestJS · BullMQ · PostgreSQL · pgvector

[Open the DevForge AI app](https://devforge-ai.netlify.app/)

<p>
  <img
    src="https://img.shields.io/badge/Windows-0078D4?style=flat-square"
    alt="Windows"
  />
  <img
    src="https://img.shields.io/badge/Android-3DDC84?style=flat-square"
    alt="Android"
  />
  <img
    src="https://img.shields.io/badge/iOS-000000?style=flat-square"
    alt="iOS"
  />
  <img
    src="https://img.shields.io/badge/Responsive-7C3AED?style=flat-square"
    alt="Responsive"
  />
</p>

---

### Personal Portfolio Website

A full-stack portfolio with public project demos, certifications, a résumé download and email request, an AI assistant, and real-time stranger chat. It also includes a service-booking flow with Razorpay payment verification.

**Stack:** Node.js · Express.js · Socket.IO · MySQL · Render · Netlify

[Open the portfolio](https://himanshusachan.netlify.app/)

**Explore the portfolio:** [Projects](https://himanshusachan.netlify.app/#projects) · [Certificates](https://himanshusachan.netlify.app/#certificates) · [AI Assistant & Stranger Chat](https://himanshusachan.netlify.app/#chat) · [Book a Service](https://himanshusachan.netlify.app/#hire)

**Public tools:** [IP & Network Info](https://himanshusachan.netlify.app/tools) · [Live Code Editor](https://himanshusachan.netlify.app/collab)

<details>
<summary><strong>Six more projects featured on the portfolio</strong></summary>

| Project | Link |
| :--- | :--- |
| Hospital Management System | [Source code](https://github.com/himanshusachan2507/Hospital-Management-System-HMS-) |
| QR Code Generator | [Live demo](https://himanshusachanqr.netlify.app/) |
| PieChat | [Source code](https://github.com/himanshusachan2507/Piechat-App) |
| Currency Converter | [Live demo](https://himanshusachancurrencyconverter.netlify.app) |
| ATS Resume Checker | [Live demo](https://himanshusachanatsscore.netlify.app/) |
| Weather App | [Live demo](https://himanshusachanweather.netlify.app) |

</details>

<p>
  <img
    src="https://img.shields.io/badge/HTML-E34F26?style=flat-square"
    alt="HTML"
  />
  <img
    src="https://img.shields.io/badge/CSS-1572B6?style=flat-square"
    alt="CSS"
  />
  <img
    src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&labelColor=black"
    alt="JavaScript"
  />
</p>

---

### Secure Admin Dashboard

Session-based authentication, role-based access, and CRUD workflows for administrative users.

**Stack:** Authentication · RBAC · CRUD

<p>
  <img
    src="https://img.shields.io/badge/Auth-Secure-success?style=flat-square"
    alt="Auth · Secure"
  />
  <img
    src="https://img.shields.io/badge/CRUD-RBAC-blue?style=flat-square"
    alt="CRUD · RBAC"
  />
</p>

---

### Contact Form System

Contact submissions with validation and MySQL persistence.

**Stack:** Validation · MySQL

<p>
  <img
    src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square"
    alt="MySQL"
  />
  <img
    src="https://img.shields.io/badge/Validation-Enabled-success?style=flat-square"
    alt="Validation · Enabled"
  />
</p>

---

### Analytics Dashboard

Data visualization with search, filters, and CSV export.

**Stack:** Search · Filters · CSV

<p>
  <img
    src="https://img.shields.io/badge/Data%20Visualization-orange?style=flat-square"
    alt="Data Visualization"
  />
  <img
    src="https://img.shields.io/badge/Export-CSV-informational?style=flat-square"
    alt="Export · CSV"
  />
  <img
    src="https://img.shields.io/badge/Search%20%26%20Filter-8957e5?style=flat-square"
    alt="Search &amp; Filter"
  />
</p>

---

## Engineering Walkthroughs

### From a GitHub repository to a cited answer

1. **Connect.** A user connects a GitHub repository to DevForge AI.
2. **Index.** A background worker reads and indexes source files in batches.
3. **Retrieve.** pgvector finds code relevant to the user’s question.
4. **Stream.** The NestJS service streams the answer to the React client over SSE.
5. **Inspect.** The user can see the source-file citations or cancel the response.

### From a production bug to a visible fix

| Workflow | User-visible result |
| :--- | :--- |
| **Medication orders** | Deleting a PRN order closes the modal and restores the Add New action. |
| **Home Info** | Saved edits appear in the interface without a page reload. |
| **Fire extinguisher locations** | Deleted locations no longer remain visible in the list after deletion. |

### How the portfolio is deployed

**GitHub → Netlify** for the frontend and **GitHub → Render** for the Express API. MySQL holds application data, and the live app demonstrates integrations across chat, sign-in, and payments.

---

## Education

| Qualification | Institution | Years |
| :--- | :--- | :--- |
| Master of Computer Applications (MCA) | Dr. A.P.J. Abdul Kalam Technical University, Lucknow | 2021–2023 |
| Bachelor of Science (B.Sc.) | C.S.J.M. University, Kanpur | 2018–2021 |

---

<details>
<summary><strong>More on the portfolio and production work</strong></summary>

### Personal portfolio

- Responsive pages showcase projects, skills and experience.
- A Node.js and Express.js API handles backend features.
- Socket.IO supports real-time stranger chat with selectable conversation modes.
- Google OAuth handles sign-in.
- Groq powers Himanshu AI, which has its own chat mode alongside Stranger Chat.
- Razorpay signatures are verified before confirming payment.
- MySQL stores application data. The frontend also provides a contact form and a résumé email request.
- GitHub changes trigger deployments to Render and Netlify.

### Adult Family Home Connection

- **Medication orders:** restored modal dismissal and the Add New action after deleting a PRN order.
- **Home Info:** refreshed saved changes in place using AJAX.
- **Fire extinguisher locations:** removed deleted entries from the interface without a full page reload.

</details>

---

## Currently Learning

<p>
  <img
    src="https://img.shields.io/badge/System%20Design-2855B2?style=for-the-badge"
    alt="System Design"
  />
  <img
    src="https://img.shields.io/badge/Scalable%20Architecture-0e75b6?style=for-the-badge"
    alt="Scalable Architecture"
  />
  <img
    src="https://img.shields.io/badge/Performance%20Engineering-e36209?style=for-the-badge"
    alt="Performance Engineering"
  />
  <img
    src="https://img.shields.io/badge/API%20Security-d73a49?style=for-the-badge"
    alt="API Security"
  />
  <img
    src="https://img.shields.io/badge/Advanced%20Backend%20Technologies-2ea043?style=for-the-badge"
    alt="Advanced Backend Technologies"
  />
</p>

---

## GitHub Stats

<p align="center">
  <a
    href="https://github.com/himanshusachan2507"
  >
    <img
      src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=1000&color=3584D9&center=true&vCenter=true&width=750&lines=React+and+TypeScript+%7C+Node.js+and+SQL;DevForge+AI+%7C+AI-powered+GitHub+codebase+assistant;Full-Stack+Web+Developer;Java+%7C+Spring+Boot+%7C+Node.js;REST+APIs+%7C+Database+Architecture;Clean+Code+%7C+Performance+%7C+Scalability;Building+and+shipping+production+web+features"
      alt="Full-stack development, backend architecture, and DevForge AI"
    />
  </a>
</p>

<p align="center">
  <img
    src="https://komarev.com/ghpvc/?username=himanshusachan2507&label=Profile+Views&color=0e75b6&style=for-the-badge"
    alt="Profile Views"
  />
  <img
    src="https://img.shields.io/github/followers/himanshusachan2507?label=Followers&style=for-the-badge&color=1f6feb"
    alt="Followers"
  />
  <img
    src="https://img.shields.io/github/stars/himanshusachan2507?label=Total%20Stars&style=for-the-badge&color=f0c000"
    alt="Stars"
  />
</p>

<p align="center">
  <img
    height="170"
    src="https://github-readme-stats.vercel.app/api?username=himanshusachan2507&show_icons=true&theme=github_dark&hide_border=true&count_private=true&include_all_commits=true"
    alt="Stats"
  />
  <img
    height="170"
    src="https://github-readme-stats.vercel.app/api/top-langs/?username=himanshusachan2507&layout=compact&theme=github_dark&hide_border=true"
    alt="Top Languages"
  />
</p>

---

## GitHub Streak

<p align="center">
  <img
    src="https://streak-stats.demolab.com/?user=himanshusachan2507&theme=github_dark&hide_border=true"
    alt="Streak"
  />
</p>

---

## Developer Mindset

```javascript
const himanshu = {
  role: "Full Stack Developer",
  flagshipProject: "DevForge AI (responsive web app for Windows, Android, and iOS)",
  appliedAI: ["Gemini API", "Groq API", "RAG", "Vector Search"],
  backend: ["Node.js", "Express.js", "NestJS", "Java", "Spring Boot"],
  frontend: ["React", "TypeScript", "JavaScript", "HTML", "CSS", "Bootstrap"],
  database: ["MySQL", "PostgreSQL", "pgvector", "Redis", "MongoDB (basic hands-on)"],
  focus: ["Scalable Systems", "REST APIs", "Performance", "Applied AI"],
  portfolio: "https://himanshusachan.netlify.app/",
  email: "ashusingh7355@gmail.com",
  mindset: "Build • Learn • Optimize • Repeat"
};
```

---

## Let's Work Together

I am open to collaborations, freelance work, and Full-Stack or Backend Developer opportunities, including roles that build AI features into web products.

**For recruiters:** [LinkedIn](https://www.linkedin.com/in/himanshu-sachan7267) · [Portfolio](https://himanshusachan.netlify.app/) · [Email](mailto:ashusingh7355@gmail.com)

<p align="center">
  <a
    href="https://himanshusachan.netlify.app/"
  >
    <img
    src="https://img.shields.io/badge/VIEW%20PORTFOLIO-00C7B7?style=for-the-badge"
    alt="VIEW PORTFOLIO"
  />
  </a>
  <a
    href="https://devforge-ai.netlify.app/"
  >
    <img
    src="https://img.shields.io/badge/TRY%20DEVFORGE%20AI-2855B2?style=for-the-badge"
    alt="TRY DEVFORGE AI"
  />
  </a>
  <a
    href="mailto:ashusingh7355@gmail.com"
  >
    <img
    src="https://img.shields.io/badge/LET%27S%20TALK-2563EB?style=for-the-badge"
    alt="Contact Himanshu by email"
  />
  </a>
</p>

<h3 align="center">
  If you like my work, consider following me and checking out my repositories
</h3>

<!-- ============================ FOOTER ============================ -->
<p align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:14294A,100:2855B2&height=120&section=footer"
    width="100%"
    alt="Footer"
  />
</p>
