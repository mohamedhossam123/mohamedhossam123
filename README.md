<!--
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║   MOHAMED HOSSAM // SYSTEMS UNDER PRESSURE                                   ║
║                                                                              ║
║   This README is intentionally designed like an engineering control room,    ║
║   not a conventional developer portfolio.                                    ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
-->

<div align="center">

<pre>
███╗   ███╗ ██████╗ ██╗  ██╗ █████╗ ███╗   ███╗███████╗██████╗
████╗ ████║██╔═══██╗██║  ██║██╔══██╗████╗ ████║██╔════╝██╔══██╗
██╔████╔██║██║   ██║███████║███████║██╔████╔██║█████╗  ██║  ██║
██║╚██╔╝██║██║   ██║██╔══██║██╔══██║██║╚██╔╝██║██╔══╝  ██║  ██║
██║ ╚═╝ ██║╚██████╔╝██║  ██║██║  ██║██║ ╚═╝ ██║███████╗██████╔╝
╚═╝     ╚═╝ ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝╚═╝     ╚═╝╚══════╝╚═════╝

                    SYSTEMS UNDER PRESSURE
</pre>

### `FULL-STACK ENGINEER // BACKEND-FIRST // PRODUCTION SYSTEMS`

**I don't just build features. I find what breaks when everybody uses them at once.**

<br>

`● CURRENTLY IN PRODUCTION @ ETQAAN`

</div>

---

<div align="center">

## ⚠️ LIVE LOAD SNAPSHOT

| `25,000+` | `~24` | `1,000` | `82% ↓` | `56% ↓` |
|:---:|:---:|:---:|:---:|:---:|
| Students served | Schools worldwide | Concurrent users tested | Race-condition failures | Architecture cost |
| **ETQAAN** | **GLOBAL** | **K6 SPIKE TEST** | **NILE UNIVERSITY** | **SYSTEM REDESIGN** |

</div>

---

```text
[ SYSTEM BOOT ]

identity ............. Mohamed Hossam
role ................. Full-Stack Developer @ Etqaan
status ............... SHIPPING
primary mode ......... Backend / Systems / Performance
current mission ...... make production software survive reality
education ............ B.Sc. Computer Science @ Nile University
cgpa ................ 3.7 / 4.0
graduation ........... October 2028

[ ALL SYSTEMS OPERATIONAL ]
```

---

# `/what_i_actually_do`

Most developers meet a system while it is behaving.

I like meeting it when:

```text
1000 users hit it at once
the database starts screaming
threads begin disappearing
queries multiply
connections stall
students are mid-exam
internet becomes unreliable
and "works on my machine" stops mattering
```

That is where I do my best work.

I build and debug software around:

`concurrency` · `database performance` · `real-time systems` · `offline-first flows` · `caching` · `background jobs` · `load testing` · `reliability` · `system design`

---

# `/current_incident_room`

## ETQAAN
### Full-Time Full-Stack Developer
**Dec 2025 → Present · Giza, Egypt**

> Production exam-management platform serving **25,000+ students across ~24 schools worldwide**.

Instead of a job description, here is the incident log.

```text
INCIDENT 001
────────────
SYMPTOM
Database load explodes under concurrency.

ROOT CAUSE
EF Core .Include() chains creating a Cartesian explosion.

ACTION
Profiled the query path, removed inefficient loading patterns,
and eliminated N+1 behavior hitting SQL Server.

RESULT
A backend capable of handling production traffic far more efficiently.
```

```text
INCIDENT 002
────────────
SYMPTOM
Backend becomes unstable during peak concurrent exam sessions.

ROOT CAUSE
Thread-pool exhaustion caused by parallel database query execution.

ACTION
Refactored the execution model and reduced unnecessary parallel work.

RESULT
Reliable scaling to thousands of simultaneous exam-session users.
```

```text
INCIDENT 003
────────────
SYMPTOM
Students can lose connectivity during an exam.

CONSTRAINT
The exam cannot simply stop working.

SYSTEM BUILT
offline-first answer capture
        ↓
local persistence
        ↓
background synchronization
        ↓
session heartbeat monitoring
        ↓
server reconciliation

RESULT
A faster and more resilient exam-delivery experience under unstable networks.
```

```text
LOAD TEST
─────────
tool ................. k6
spike ................. 1,000 concurrent users
target ................ major API endpoints
goal .................. break the system before users do
```

And yes — **I am still at Etqaan, still shipping.**

---

# `/before_etqaan`

## IECC — NilePreneurs
### Software Engineer Intern
**Jul 2025 → Apr 2026**

I worked on a reservation system inside the Nile University mobile app used by **5,000+ weekly users**.

### The interesting parts:

```text
REAL-TIME
Django Channels + Redis
→ instant booking notifications
→ live slot availability

CONCURRENCY
advanced controls
→ race-condition failure rate ↓ 82%

CACHING
Redis Cache-Aside
→ faster slot fetching
→ consistency preserved
→ double booking prevented

BACKGROUND WORK
Celery + Redis
→ reliable task execution

ARCHITECTURE
system redesign
→ cost ↓ ~56%

CLOUD
Azure scheduled jobs
→ reservation logic
→ weekly quota resets
```

---

# `/proof_i_can_build_from_zero`

## MEMZY

**Full-stack social platform**  
`Next.js` + `.NET Core` + `SQL Server`

```text
AUTH ................. JWT
MESSAGING ............ WebSockets
API .................. REST
FRONTEND ............. Next.js + Tailwind
DATABASE ............. SQL Server
PERFORMANCE .......... page load ↓ ~20%
RESULT ................ 1st Place — GDG NU Full-Stack Competition
```

### → [OPEN MEMZY](https://github.com/mohamedhossam123/Memzy)

---

# `/teaching_the_system`

## Microsoft Learn Student Ambassadors — Nile University
### Founder of Software Development @ MSC NU
**Aug 2025 → Apr 2026**

I have taught software engineering to **hundreds of students**, including:

```text
.NET
backend development
frontend development
OOP
ORMs
async vs sync
modern software-engineering practices
```

Teaching forced me to understand concepts well enough to explain **why** they work, not only how to type them.

---

# `/stack_trace`

```text
LANGUAGES
├── C#
├── Python
├── TypeScript
├── JavaScript
├── C++
└── C

BACKEND
├── .NET Core
├── Django
├── Redis
├── RabbitMQ
└── Kafka

FRONTEND
├── Next.js
├── React Native
├── HTML
└── CSS

DATA
├── SQL Server
├── PostgreSQL
└── Redis

CLOUD + INFRA
├── Docker
├── Azure
├── Git
└── Microservices

PROTOCOLS + SYSTEMS
├── REST
├── GraphQL
├── WebSockets
├── JWT
├── API Keys
├── Cache-Aside
├── Background Jobs
└── Offline-First Architecture

TESTING + PERFORMANCE
├── Unit Testing
├── E2E Testing
├── k6 Load Testing
└── Stress / Spike Testing
```

---

# `/engineering_philosophy`

```csharp
while (system.IsUnderPressure)
{
    Measure();
    FindTheActualBottleneck();
    FixRootCause();
    TestAgain();
}
```

I care less about making architecture **look complicated** and more about making systems:

- fast
- observable
- understandable
- resilient
- cost-efficient
- correct under concurrency

---

# `/mission_control`

<div align="center">

### THE NUMBERS THAT MATTER

<table>
<tr>
<td align="center"><b>25,000+</b><br>students</td>
<td align="center"><b>5,000+</b><br>weekly users</td>
<td align="center"><b>1,000</b><br>concurrent-user spike test</td>
<td align="center"><b>82%</b><br>race-condition reduction</td>
<td align="center"><b>~56%</b><br>cost reduction</td>
</tr>
</table>

</div>

---

# `/education`

```text
NILE UNIVERSITY
B.Sc. Computer Science

CGPA ................ 3.7 / 4.0
Graduation ........... October 2028
```

---

# `/github_telemetry`

<div align="center">

<img
  src="https://github-readme-stats.vercel.app/api?username=mohamedhossam123&show_icons=true&hide_border=true&rank_icon=github"
  height="165"
  alt="Mohamed Hossam GitHub statistics"
/>

<img
  src="https://github-readme-stats.vercel.app/api/top-langs/?username=mohamedhossam123&layout=compact&hide_border=true"
  height="165"
  alt="Mohamed Hossam most used languages"
/>

</div>

<sub>Public GitHub statistics show repository activity, not the full scope of my production engineering work.</sub>

---

# `/open_connection`

<div align="center">

### If your system is slow, overloaded, inconsistent, or mysteriously dying under traffic...

### **that's the interesting part.**

<br>

[![GitHub](https://img.shields.io/badge/GITHUB-@mohamedhossam123-181717?style=for-the-badge&logo=github)](https://github.com/mohamedhossam123)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-MOHAMED_HOSSAM-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohamedhossam-070a1332a)
[![Email](https://img.shields.io/badge/EMAIL-CONNECT-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mohamedhossam25709@gmail.com)

<br><br>

<pre>
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│   BUILD IT.                                                  │
│   LOAD IT.                                                   │
│   BREAK IT.                                                  │
│   FIND OUT WHY.                                              │
│   MAKE IT SURVIVE.                                           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
</pre>

</div>
