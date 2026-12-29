<img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:0D1117,50:00ADD8,100:D97757&text=Francisco%20Argando%C3%B1a&fontColor=FFFFFF&fontSize=42&fontAlignY=38&desc=Software%20Engineer%20%C2%B7%20Go%20%C2%B7%20AI-Augmented%20Development&descAlignY=60&descSize=16" width="100%" alt="Francisco Argandoña" />

<p align="center">
  <a href="https://github.com/AtsukaDeus">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3500&pause=900&color=00ADD8&center=true&vCenter=true&width=640&lines=Software+Engineer;Building+fast%2C+simple+backends+in+Go;AI-augmented+development+with+agents;Claude+Code+%C2%B7+OpenCode+%C2%B7+MCP" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/francisco-argandona-dev"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://atsuka-portafolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://stegcoding.com"><img src="https://img.shields.io/badge/stegcoding.com-00ADD8?style=flat-square&logo=googlechrome&logoColor=white" alt="stegcoding.com" /></a>
  <a href="mailto:fcomaths@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=AtsukaDeus&label=Profile%20views&color=00ADD8&style=flat-square" alt="Profile views" />
</p>

---

## About me

**Software Engineer** focused on backend systems, automation and cloud infrastructure, with **Go** as my main language and **AI agents** built into my daily workflow.

- **Backend first:** REST APIs, microservices and concurrent services in Go, shipped with Docker and CI/CD on AWS.
- **AI-augmented engineering:** I work with Claude Code and OpenCode as pair programmers to design, refactor, review and automate.
- **Pragmatic:** clean code, real optimization across database, backend and frontend, and no over-engineering.
- **Product-minded:** I like building tools that automate, simplify and scale real-world processes.

---

## Go at the core

<table>
<tr>
<td width="62%" valign="top">

Go is my primary tool for backend software: lightweight binaries, native concurrency and simple deployments.

- HTTP services and APIs built on `net/http` and the standard library, without unnecessary frameworks.
- Concurrent workers and pipelines with goroutines and channels.
- CLI tools and infrastructure automation.
- Minimal containers with multi-stage builds and Docker Compose.
- PostgreSQL with versioned migrations and explicit SQL.

</td>
<td width="38%" align="center" valign="middle">

<img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" /><br/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" /><br/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" /><br/>
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge" alt="AWS" /><br/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />

</td>
</tr>
</table>

---

## Selected work

Most of my production work lives in private repositories (client and internal projects). Here is an overview of what I build.

<table>
<tr>
<td colspan="2" valign="top">

### 🛡️ Domain Warden &nbsp;<img src="https://img.shields.io/badge/private-30363D?style=flat-square" alt="Private" />
**Typosquatting and brand-impersonation monitoring platform.**
Generates 15–30k look-alike variants per protected domain (homoglyphs, IDN, bitsquatting, keyboard typos, ~1,450 TLDs), then continuously sweeps DNS, RDAP/WHOIS and Certificate Transparency logs. Detects freshly registered domains, domains that start receiving email, new TLS certificates and infrastructure shared across variants, and builds ready-to-send abuse reports with the evidence.

`Go` `PostgreSQL` `rate-limited concurrent DNS` `RDAP` `crt.sh` `cron scheduling` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📦 Customs brokerage platform &nbsp;<img src="https://img.shields.io/badge/private-30363D?style=flat-square" alt="Private" />
Operations system for a customs agency: shipment lifecycle across a 10-stage workflow, document management, reviewer observations and a full audit trail. Session auth with login rate limiting.

`Go stdlib` `PostgreSQL` `Docker`

</td>
<td width="50%" valign="top">

### 🧾 Customs declaration engine &nbsp;<img src="https://img.shields.io/badge/private-30363D?style=flat-square" alt="Private" />
API that validates customs declarations (DIN) against a single rules engine and, only when valid, generates the official XML through a domain-first adapter. Designed to integrate with ERPs and third-party systems.

`Go` `Gin` `encoding/xml`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔐 [ATSUKA-BFD](https://github.com/AtsukaDeus/ATSUKA-BFD) &nbsp;<img src="https://img.shields.io/badge/open_source-00ADD8?style=flat-square" alt="Open source" />
Brute-force detection engine for login endpoints: per-IP attempt tracking, configurable alert thresholds and thread-safe event processing, with a simulator for testing.

`Go` `concurrency` `security`

</td>
<td width="50%" valign="top">

### 🌐 Filtering forward proxy &nbsp;<img src="https://img.shields.io/badge/private-30363D?style=flat-square" alt="Private" />
HTTP/HTTPS forward proxy with `CONNECT` tunneling over hijacked TCP connections and a domain blocklist managed from PostgreSQL.

`Go net/http` `TCP` `PostgreSQL` `Docker`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🎓 Education platform backend &nbsp;<img src="https://img.shields.io/badge/private-30363D?style=flat-square" alt="Private" />
Modular REST backend for a tutoring platform: users and profiles, teachers, classes, posts and chat, with JWT auth and domain-based package layout.

`Go` `Gin` `GORM` `PostgreSQL` `JWT`

</td>
</tr>
</table>

---

## Building with AI agents

I integrate AI agents across the whole development lifecycle, while engineering judgment stays on the human side.

<p align="center">
  <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude" />
  <img src="https://img.shields.io/badge/Claude_Code-191919?style=for-the-badge&logo=claude&logoColor=D97757" alt="Claude Code" />
  <img src="https://img.shields.io/badge/OpenCode-0D1117?style=for-the-badge&logo=gnometerminal&logoColor=white" alt="OpenCode" />
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
</p>

| Area | How I use it |
| --- | --- |
| **Agentic development** | Claude Code and OpenCode in the terminal to implement features, refactor and debug against the real codebase. |
| **Agent orchestration** | Subagents and multi-step workflows for parallel work: code exploration, review and testing. |
| **MCP integrations** | Connecting agents to tools, databases and services through the Model Context Protocol. |
| **Automation** | Custom hooks, commands and skills to standardize reviews, commits and deployments. |
| **Quality** | AI-assisted code review, test generation and technical docs kept next to the code. |

---

## Tech stack

<table>
<tr>
<td><b>Languages</b></td>
<td>
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
</td>
</tr>
<tr>
<td><b>Backend</b></td>
<td>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" />
<img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
<img src="https://img.shields.io/badge/Express-404D59?style=flat-square&logo=express&logoColor=white" alt="Express" />
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
</td>
</tr>
<tr>
<td><b>Frontend &amp; mobile</b></td>
<td>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" />
<img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo" />
<img src="https://img.shields.io/badge/Ionic-3880FF?style=flat-square&logo=ionic&logoColor=white" alt="Ionic" />
</td>
</tr>
<tr>
<td><b>Databases</b></td>
<td>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
<img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
<img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle" />
</td>
</tr>
<tr>
<td><b>Infrastructure</b></td>
<td>
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square" alt="AWS" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
</td>
</tr>
<tr>
<td><b>AI &amp; agents</b></td>
<td>
<img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude" />
<img src="https://img.shields.io/badge/Claude_Code-191919?style=flat-square&logo=claude&logoColor=D97757" alt="Claude Code" />
<img src="https://img.shields.io/badge/OpenCode-0D1117?style=flat-square&logo=gnometerminal&logoColor=white" alt="OpenCode" />
<img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
</td>
</tr>
</table>

---

## Activity

<p align="center">
  <img src="https://raw.githubusercontent.com/AtsukaDeus/AtsukaDeus/output/github-contribution-grid-snake-dark.svg" width="100%" alt="Contribution snake" />
</p>

---

<p align="center">
  <i>"Elegance in code lies in its simplicity, not its complexity."</i><br/>
  <i>"A fan of solving real problems, not of the framework of the month."</i>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&section=footer&color=0:D97757,50:00ADD8,100:0D1117" width="100%" alt="" />
