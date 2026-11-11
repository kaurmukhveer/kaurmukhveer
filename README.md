# Hi, I'm Mukhveer Kaur 👋

Computer Science graduate (University of Ottawa, 2026) based in Ottawa. I build and test software: backend APIs, automated test suites, and CI pipelines. Before software, I spent two years testing and verifying aerospace electronic systems and three years supporting a 5,000+ user IT environment, so I tend to think about how things fail and how to prove they work.

I'm looking for roles in **software development, QA / test automation, and technical systems**.

🌐 [Full portfolio](https://kaurmukhveer.github.io/mukhveer-kaur-portfolio/) · 🖥️ [Front-end projects](https://mukhveer-portfolio.vercel.app/) · 📫 [LinkedIn](https://linkedin.com/in/mukhveerkaur) · 📍 Ottawa, ON

---

## 🔧 What I work with

| Area | Tools |
|---|---|
| **Languages** | Python, JavaScript, Java, SQL |
| **Testing & CI** | pytest, Jest, Supertest (API tests), GitHub Actions, Bash smoke test in CI, manual & functional testing |
| **Backend** | Node.js, Express.js, REST APIs, JWT auth, role-based access control, RabbitMQ |
| **Data** | PostgreSQL, Supabase, SQLite, pandas, scikit-learn |
| **Frontend** | React, React Router, Bootstrap, HTML/CSS |
| **Infrastructure** | Docker / Docker Compose, Linux, Git, networking (routing, VLANs, IPv6, TCP/IP, DNS, DHCP) |

---

## 🚀 Featured Projects

### [Test-Failure Triage Assistant](https://github.com/kaurmukhveer/test-failure-triage-rag)
`Python` `Gemini API` `numpy` `pytest` `GitHub Actions`

A command-line tool that reads a failing test's log, finds the closest known-issue notes with embeddings and cosine similarity, and asks an LLM for a diagnosis that may cite only those notes. If nothing matches, it says so instead of guessing.
- Safeguards: treats log text as untrusted input and removes any citation that was not among the retrieved notes
- 20 offline **pytest** tests with a fake embedder and fake model, run in **GitHub Actions** on Python 3.11 and 3.12
- Evaluation script: 13/13 triage accuracy on a small set of synthetic labelled logs (synthetic data, not production accuracy)
- Built with AI-assisted coding; I set up, ran, debugged and verified each step

### [Order Events: Messaging System with Automated Test Suite](https://github.com/kaurmukhveer/rabbitmq-order-events)
`Python` `pytest` `Jest` `GitHub Actions` `Docker` `RabbitMQ` `Node.js` `SQLite`

A producer/consumer system with a secured REST API, built to learn asynchronous messaging and test automation end to end.
- **pytest** suite for the Python message-schema validator and **Jest** unit/API tests using a mocked broker and in-memory database
- **GitHub Actions** CI runs both suites on Linux and macOS, then starts RabbitMQ as a service container for an end-to-end smoke test
- JWT authentication with admin/customer roles, manual message acknowledgement, and Docker Compose deployment
- Built with AI-assisted coding; I reviewed, tested, and verified every component, and debugged the CI pipeline from failing to green

### [Mental Wellbeing Web Application (Honours Project)](https://github.com/kaurmukhveer/mental-wellbeing-chatbot-portfolio)
`Node.js` `Express` `PostgreSQL` `Supabase` `JWT` `React` `Netlify` `Render`

A full-stack AI chatbot app, built with a project partner and deployed to a live cloud environment. *Portfolio repo: architecture and engineering write-ups; source code is not public.*
- **My work:** backend authentication and API layer: JWT in HTTP-only cookies, bcrypt, auth middleware, REST endpoints
- Debugged a production cross-origin cookie issue (login 200, then 401) and fixed it with a same-origin API proxy
- Manually tested the partner-built RAG (retrieval-augmented generation) chatbot pipeline

### [YouBelong: Community Engagement Platform (Capstone)](https://github.com/Yash3842/You-Belong)
`React` `TypeScript` `React Router`

A front-end prototype built by a 7-member team across two universities with 5+ community organizations.
- Gathered requirements from community partners and translated them into specifications
- Built (AI-assisted) and manually tested the admin dashboard, user, event, and feedback management screens

### Front-end & UI/UX projects (individual)
- [**Bilingual Food Price Dashboard**](https://github.com/kaurmukhveer/food-price-dashboard): English/French data dashboard in React with full UI localization ([live](https://food-price-dashboard.vercel.app/))
- [**GreenCare Lawn Services**](https://github.com/kaurmukhveer/greencare-lawn-service): customer and admin booking flows with React Router ([live](https://greencare-lawn-service.vercel.app/))
- [**Portfolio Website**](https://github.com/kaurmukhveer/portfolio-website): component-based React site showcasing my front-end and UI/UX work ([live](https://mukhveer-portfolio.vercel.app/))
- **Bloom Memory**: persona-driven memory card game ([live](https://bloom-memory.vercel.app/)) · **TechNest**: e-commerce prototype ([live](https://technest-ecommerce-azure.vercel.app/))

### Academic team projects
- [**Software Requirements Engineering**](https://github.com/kaurmukhveer/software-requirements-engineering-project): stakeholder analysis, user stories, UML, requirements specification
- [**Hotel Booking: Relational Design**](https://github.com/kaurmukhveer/hotel-booking-relational-design) and [**Legacy Prototype**](https://github.com/kaurmukhveer/hotel-booking-legacy-prototype): ER modelling and a partially completed Java/Spring Boot booking prototype (team project)

---

## 💼 Background

- **Information Technology Support Technician**, Faculty of Science, University of Ottawa (2022–2026): supported 2,000+ faculty, staff and researchers through TOPdesk tickets; deployed 100+ workstations across 8+ labs with SCCM and PXE imaging; placed computers in the correct Active Directory containers and logged every configuration
- **Electronic Technician**, Star Navigation Systems Group Ltd. (2020–2022): functional testing and hardware/software verification of aerospace electronics against acceptance criteria, root-cause analysis, test fixtures
- **Education:** Honours B.Sc. Computer Science, University of Ottawa (October 2026, Dean's Honour List Winter 2026) · Electronics Engineering Technician Diploma, Sheridan College

---

## 📚 Currently learning

- Expanding test automation: API testing with pytest + `requests`, test reporting
- Optical networking fundamentals (DWDM, pluggable optics)
- Deeper Python and Java
