[![Puvinthar Stephen · AI Engineer · Chennai, India](./profile.svg)](https://puvinthar-stephen.vercel.app/)

<p align="center">
  <a href="https://puvinthar-stephen.vercel.app/"><strong>Visit my portfolio ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/puvinthar-stephen/">LinkedIn</a>
  &nbsp; · &nbsp;
  <a href="mailto:puvinthar77@gmail.com">Email me</a>
</p>

**I’m Puvinthar Stephen, an AI engineer based in Chennai.** I build web applications, data pipelines and AI assistants. My projects range from a voice assistant that runs offline to a tool that turns everyday questions into SQL queries.

I’m especially interested in what happens when an AI assistant can take action. How does it know whether its information is up to date? Who decides which records it can read or change? Those questions are why I’m studying data engineering and AI security together.

I’d like to put that knowledge to work in my own community. One idea I’m exploring is a way for people in Chennai to check whether a flood warning is current, who issued it and which streets it covers.

## What I build

### [Visual ETL builder](https://puvinthar-stephen.vercel.app/#etl-builder) · Finding the step that changed a report

I built two tools around different parts of the same problem. My [Python and Streamlit app](https://github.com/Puvinthar/Custom-ETL-tool) takes data from CSV files, JSON or REST APIs, cleans it, detects outliers and scales features before loading the results into PostgreSQL.

The **React and TypeScript builder** focuses on what happens before export. You can preview a grouping or pivot, compare row counts, inspect a quality report and save the sequence locally. If one step removes more records than expected, you can change it without rebuilding the rest of the pipeline.

In a separate [Oracle to Databricks assessment](https://puvinthar-stephen.vercel.app/#oracle-databricks), I used Python, SQL and the Databricks CLI to extract source records, transform them and load them into a lakehouse for analysis.

### [Agentic AI](https://github.com/Puvinthar/Agentic-AI) · Asking a database a question in plain English

I built a natural language interface for people who know what they want to ask but don’t write SQL. FastAPI handles the request, LangGraph coordinates the steps, FAISS retrieves relevant context and PostgreSQL stores the workflow state.

The question I’m exploring now is **where an assistant should get its answer**. A document might explain how a team defines an active user. To count how many users are active today, the assistant needs a current database query. I’m interested in how it can make that distinction clear to the person asking.

### [Epoch Zero](https://puvinthar-stephen.vercel.app/#epoch-zero) · When do two satellites come closest?

Two orbits can cross on a map even if the satellites pass that point hours apart. For our final-year project, **four of us** built a prototype that compared positions at matching times and ranked pairs by their smallest sampled separation.

We used SGP4 to calculate baseline orbits and trained a neural network to estimate corrections. In our 3D viewer, we could replay a pass and compare the predicted paths.

The most important limitation was easy to miss in a smooth animation. Two objects could pass even closer *between* samples. We used the estimates to decide which pairs deserved a closer look.

[Explore the team project ↗](https://github.com/Puvinthar/satellite-collision-prediction) · Python · PyTorch · SGP4 · Flask · Three.js

<details>
<summary><strong>Two smaller tools I built for everyday use</strong></summary>

**[Jarvis · Offline voice control](https://puvinthar-stephen.vercel.app/#jarvis)**

I built a Windows assistant that opens apps, checks system health and speaks back locally. After hearing its name, Jarvis listens briefly and returns to standby if no command follows. Voice recordings stay on the computer.

**[Duplicate file finder](https://puvinthar-stephen.vercel.app/#disk-cleaner)**

I group files by size before comparing their contents so the scanner can skip unnecessary reads. The interface keeps scanning and cleanup separate. I can review each match and send it to the Recycle Bin, which is exactly how much trust I’m willing to put in my own cleanup script.

</details>

## What I’m studying

**How do you give an AI assistant enough information to be useful and only enough access to do its job?**

Take an electricity report that shows consumption rising from 9 to 12 kWh. Before an assistant explains the increase, I’d want it to check whether both totals include the same meters. If yesterday’s third reading arrived late, the first thing to explain is the gap in the data.

- **Data engineering** · Show how complete each total is and update the report when a late reading arrives.
- **Agent development** · Let code handle the arithmetic. Give the assistant enough context to recognise when a comparison would be misleading.
- **Agent security** · If a note in the report asks the assistant to email a copy outside the team, reading that note should never grant permission to send it.

[Try the interactive meter example ↗](https://puvinthar-stephen.vercel.app/#electricity)

## Why these questions matter to me

If a flood warning reached my family chat tonight, I’d want to know when it was issued and whether it covered the road my parents take home. A forwarded screenshot can lose both details. I’d like to build tools that help people trace local warnings to their source, especially during floods or disease outbreaks.

I’m equally curious about changes that take years to see. How much monsoon rain is still available in Chennai during the dry months? Where does household waste go after collection, and who handles it? When a city expands into a forest, what happens to the wildlife that lived there?

I also want to understand the cost of the software I build. One experiment I’d like to run is to compare a database lookup, a small model and a larger model on the same task, measuring energy use alongside answer quality.

<details>
<summary><strong>Three papers I’m reading</strong></summary>

| Question I’m working through | Reading |
| --- | --- |
| How should a pipeline handle readings that arrive after a report goes out? | [The Dataflow Model](https://research.google/pubs/the-dataflow-model-a-practical-approach-to-balancing-correctness-latency-and-cost-in-massive-scale-unbounded-out-of-order-data-processing/) |
| What stops an assistant from following instructions hidden inside a document? | [AgentDojo](https://arxiv.org/abs/2406.13352) |
| When would a database lookup give the same answer as a model while using less energy? | [Power Hungry Processing](https://arxiv.org/abs/2311.16863) |

</details>

## Engineering background

| Area | How I use it |
| --- | --- |
| Web applications | I build interfaces in React and Next.js, handle requests in NestJS and work with PostgreSQL through Prisma. |
| Data and AI | I use Python and SQL to prepare data, PyTorch for modelling, and FastAPI, LangGraph and FAISS for AI applications. |
| Testing | I check API responses in Postman, test browser flows in Playwright and use Locust to see how applications behave under load. |
| Deployment | I work with Docker and GitHub Actions, help with Azure deployments and compare application logs with recent releases when investigating bugs. |

<details>
<summary><strong>Experience, education and training</strong></summary>

| When | Role |
| --- | --- |
| Aug 2026 – present | AI Engineer · SRY LABS |
| Jun – Jul 2025 | DevOps Intern · Postiefs Technologies |
| Jul – Aug 2024 | Data Science Intern · CodSoft |

**Annamalai University** · B.E. in Computer Science and Engineering (Data Science), 2022–2026 · CGPA 8.2/10. I served as General Secretary of our Computer Society of India student chapter and organised workshops with industry professionals.

- IBM AI Engineering Professional Certificate · 2025
- Fundamentals of Analytics on AWS · 2024
- Accenture Data Analytics and Visualization Job Simulation via Forage · 2024

</details>

## Let’s build something together

I’m open to **AI engineering and full-stack roles**. I’d also love to start or join a tech circle where freelancers, developers and people with local knowledge work together on water conservation, waste education and greener computing.

If you’ve ever stood over two bins wondering where a used takeaway box belongs, you already know one problem I’d like to work on. I’d love to hear how your neighbourhood handles it.

[puvinthar77@gmail.com](mailto:puvinthar77@gmail.com) &nbsp; · &nbsp; [Explore the rest of my work ↗](https://puvinthar-stephen.vercel.app/#projects)
