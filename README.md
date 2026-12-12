<div align="center">

<h1>Adarsh Engu</h1>

<p><strong>CS undergrad at GRIET, Hyderabad &middot; backend systems and applied ML &middot; competitive programmer</strong></p>

<p>
<a href="mailto:adarsh7147@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>
<a href="https://www.linkedin.com/in/adarsh-engu-17mar07/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="https://leetcode.com/u/Adarsh7147/">
  <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" />
</a>
<a href="https://codeforces.com/profile/Adarsh7147">
  <img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" />
</a>
<a href="https://github.com/Adarsh-engu">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>
</p>

</div>

---

```text
╭────────────────────────────────────────────────────────────────╮
│  adarsh@github  ~                                              │
╰────────────────────────────────────────────────────────────────╯

adarsh@github:~$ whoami
Adarsh Engu · third-year CS undergrad at GRIET, Hyderabad (2028)

adarsh@github:~$ cat ~/.profile
CGPA 9.12
Technical Domain Lead, ACM GRIET Student Chapter (since Aug 2026)
Backend systems, applied ML, competitive programming

adarsh@github:~$ ls ~/projects
CaseBridge/   complaint overlap engine for AICTE bureaus
VeriTrust/    RAG that checks its own claims, corrects or abstains
Tel-Setu/     LLM extraction + GraphSAGE matcher on a schedule graph
Veritas/      earnings calls vs SEC filings (in progress)
acm-website/  chapter site for ACM GRIET

adarsh@github:~$ cat stack.txt
languages   C · Java · Python · TypeScript · JavaScript
backend     FastAPI · REST APIs · PostgreSQL · Supabase
frontend    React · Next.js
ml          PyTorch · PyTorch Geometric · LangGraph · ChromaDB
tools       Git · Docker · VS Code · Vercel

adarsh@github:~$ leetcode --stats
Adarsh7147 · 465 solved (193 easy, 244 medium, 28 hard)
contest rating 1812 · top 8% globally · 49 contests

adarsh@github:~$ cat now.txt
[ ] Veritas v1: claims checked against SEC filings (target Jan 2027)
[ ] GATE CSE 2027 preparation
[ ] system design: HLD and LLD
[ ] Codeforces: 15 contests in, working toward pupil (1200+)

adarsh@github:~$ contact --list
email       adarsh7147@gmail.com
linkedin    linkedin.com/in/adarsh-engu-17mar07
leetcode    leetcode.com/u/Adarsh7147
codeforces  codeforces.com/profile/Adarsh7147

adarsh@github:~$ _
```

---

### 🧭 About Me

- 🎓 **Education:** B.Tech in Computer Science and Engineering at **GRIET, Hyderabad** (CGPA **9.12**, class of 2028).
- 🧑‍💻 **Role:** **Technical Domain Lead** at the ACM GRIET Student Chapter since Aug 2026. I run the technical side of club events and build the chapter's sites.
- 🎯 **Focus:** backend systems and applied ML. Retrieval, claim checking and graph matching, with measured results.
- 📚 **Right now:** GATE CSE 2027 prep, system design (HLD/LLD), and getting Veritas to v1.

---

### 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🏛️ <a href="https://github.com/Sohana-018/CaseBridge">CaseBridge</a></h4>
      <p><em>Cross-bureau complaint intelligence · Smart India Hackathon 2026 (team of 3, I wrote the implementation)</em></p>
      <ul>
        <li>FastAPI + React/TypeScript dashboards for AICTE bureaus to log and track complaint cases.</li>
        <li>TF-IDF overlap engine scoring <strong>F1 0.822</strong> on a 482-pair held-out set, built on 555 generated cases across 25 institutions.</li>
        <li><strong>145 backend tests</strong>, plus the SQLite to PostgreSQL (Supabase) migration.</li>
      </ul>
      <p><code>FastAPI</code> • <code>React</code> • <code>TypeScript</code> • <code>PostgreSQL</code> • <code>pytest</code></p>
      <p><a href="https://github.com/Sohana-018/CaseBridge">📂 Repository</a> &nbsp;|&nbsp; <a href="https://case-bridge-xczj.vercel.app/login">🌐 Live app</a></p>
    </td>
    <td width="50%" valign="top">
      <h4>🛡️ <a href="https://github.com/adarsh-engu/veritrust">VeriTrust</a></h4>
      <p><em>RAG that checks its own answers</em></p>
      <ul>
        <li>Every generated answer is split into claims, checked against the source documents, then corrected or refused instead of guessed.</li>
        <li>Deterministic checker plus an LLM judge, with LangGraph driving the loop and ChromaDB for retrieval.</li>
        <li><strong>10/10</strong> on a 10-question retrieval eval, then evaluated end to end on a 40-case benchmark.</li>
      </ul>
      <p><code>Python</code> • <code>LangGraph</code> • <code>ChromaDB</code> • <code>Ollama</code> • <code>FastAPI</code></p>
      <p><a href="https://github.com/adarsh-engu/veritrust">📂 Repository</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🌉 <a href="https://github.com/Adarsh-engu/SIH">Tel Setu</a></h4>
      <p><em>Report to schedule matching for infrastructure projects</em></p>
      <ul>
        <li>LLM pulls structured facts out of field reports; a two-tower GraphSAGE matcher maps them onto a schedule graph.</li>
        <li>Low-confidence matches go to a human review queue instead of being auto-assigned.</li>
        <li>FastAPI backend, Next.js frontend, node-disjoint train/val/test split so it generalizes to unseen activities.</li>
      </ul>
      <p><code>PyTorch</code> • <code>PyTorch Geometric</code> • <code>FastAPI</code> • <code>Next.js</code></p>
      <p><a href="https://github.com/Adarsh-engu/SIH">📂 Repository</a></p>
    </td>
    <td width="50%" valign="top">
      <h4>📑 <a href="https://github.com/Adarsh-engu/veritas-equity-copilot">Veritas</a></h4>
      <p><em>Equity research that checks what companies say against what they file · in progress</em></p>
      <ul>
        <li>Takes a claim from an earnings call, checks it against the company's SEC filing, and flags disagreements with both passages side by side.</li>
        <li>Filing download, chunking, embeddings and retrieval work today. The call-versus-filing comparison is what I'm building now.</li>
        <li>v1 target January 2027, with an accuracy number only once I've measured it.</li>
      </ul>
      <p><code>Python</code> • <code>PostgreSQL</code> • <code>pgvector</code> • <code>LangGraph</code> • <code>Groq</code></p>
      <p><a href="https://github.com/Adarsh-engu/veritas-equity-copilot">📂 Repository</a></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4>🎪 ACM GRIET Student Chapter</h4>
      <p><em>Club sites I built and maintain as Technical Domain Lead</em></p>
      <ul>
        <li>Recruitment portal and chapter website for the ACM student chapter at GRIET, both live.</li>
      </ul>
      <p><code>Next.js</code> • <code>TypeScript</code> • <code>Vercel</code></p>
      <p><a href="https://acm-recruitement.vercel.app">🌐 Recruitment portal</a> &nbsp;|&nbsp; <a href="https://acm-griet.vercel.app">🌐 Chapter site</a></p>
    </td>
  </tr>
</table>

---

### 🛠️ Technical Skills

| Domain | Technologies & Frameworks |
| :--- | :--- |
| **Languages** | ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) |
| **Backend & APIs** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![REST APIs](https://img.shields.io/badge/REST_APIs-02569B?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **ML & LLM** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![PyTorch Geometric](https://img.shields.io/badge/PyTorch_Geometric-3C2179?style=flat-square) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white) |
| **Tools** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) |
| **Core CS** | Data Structures & Algorithms, OOP, DBMS, Operating Systems, Computer Networks |

---

### 🏆 Competitive Programming & Achievements

| Category | Highlights |
| :--- | :--- |
| **LeetCode** | <a href="https://leetcode.com/u/Adarsh7147/"><code>@Adarsh7147</code></a> • **1812 contest rating (top 8% globally)** • **465 problems solved** (193 easy / 244 medium / 28 hard) |
| **Codeforces** | <a href="https://codeforces.com/profile/Adarsh7147"><code>@Adarsh7147</code></a> • 15 contests so far, working toward pupil (1200+) |
| **Hackathons** | **2nd place** at the GDGOC Hacktober GRIET hackathon (60+ teams) • **2nd place** in the CSI GRIET coding competition • CaseBridge built for Smart India Hackathon 2026 |
| **Certifications** | NPTEL Data Science for Engineers (**83%**) • EduSkills Google AI-ML Virtual Internship (grade O) |
| **Club** | Technical Domain Lead, **ACM GRIET Student Chapter** (since Aug 2026) |

---

### 📬 Reach Me

<p align="center">
  Open to SWE and ML internship conversations, and to anything about backend architecture or competitive programming.
</p>

<p align="center">
  <a href="mailto:adarsh7147@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/adarsh-engu-17mar07/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="https://leetcode.com/u/Adarsh7147/">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" />
  </a>
  &nbsp;
  <a href="https://codeforces.com/profile/Adarsh7147">
    <img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" />
  </a>
</p>



<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Adarsh-engu&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Adarsh-engu&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
</div>
