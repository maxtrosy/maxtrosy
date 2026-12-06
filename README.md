<!-- Profile README for github.com/maxtrosy (goes in the repo maxtrosy/maxtrosy) -->

```console
zahir@maxtrosy:~$ neofetch
         .--.            zahir@maxtrosy
        |o_o |           ----------------------------------------------
        |:_/ |           Name:      Zahir Acosta De La Asunción
       //   \ \          Role:      Backend & Data Engineering · Full-Stack
      (|     | )         Kernel:    B.Sc. Systems & Computing Eng. + B.Sc. Mathematics
     /'\_   _/`\         Distro:    Universidad del Norte (GPA 4.1/5.0, in progress)
     \___)=(___/         Location:  Barranquilla, Colombia · UTC-5 · remote
                         Shell:     Python · TypeScript · SQL
                         Packages:  FastAPI · PostgreSQL · Prisma · React · Docker
                         Langs:     es_CO (native) · en_US (C2) · de_DE (beginner)
                         Uptime:    coding since 2020
```

```console
zahir@maxtrosy:~$ cat about.txt
```

I build **backend services and data-heavy applications** with Python, FastAPI and PostgreSQL,
and I like the parts most people skip: migrations, idempotency, atomic transactions and tests.
Mathematics student on the side, so graphs, optimization and probability show up in my code.
Recently: AI code evaluation and QA at **Outlier**, and agentic coding with **Claude Code**.

```console
zahir@maxtrosy:~$ ls -l ~/projects --sort=impact
```

| Project | What it is | Stack |
|---|---|---|
| [**aquaguardian-v2**](https://github.com/maxtrosy/aquaguardian-v2) · [live](https://aquaguardian-v2.vercel.app) | Water-quality monitoring platform: 53 REST endpoints, 10 data models, hybrid anomaly detection (PyTorch autoencoder locally + rules engine in production), 60 tests | FastAPI · PostgreSQL · SQLAlchemy · Alembic · React · Docker |
| [**baq-crash-response-optimizer**](https://github.com/maxtrosy/baq-crash-response-optimizer) · [results](https://github.com/maxtrosy/baq-crash-response-optimizer/blob/main/docs/results.md) | Where to place response units in Barranquilla: pipeline over 28,865 official crash records, 82.2% geocoded to OSM intersections, maximal covering location model (MIP) — 5 units cover 78–82% of weighted demand within 4 min, 76–81% out of sample vs 36–43% random | Python · PostgreSQL/PostGIS · dbt · OSMnx · SciPy/HiGHS |
| [**co-power-market-lakehouse**](https://github.com/maxtrosy/co-power-market-lakehouse) · [results](https://github.com/maxtrosy/co-power-market-lakehouse#results-from-a-real-run) | Bronze/silver/gold lakehouse over 12 years of Colombian power-market data from the XM API: 846 ingestion windows with 0 failures, 618,265 Delta Lake events with 0 duplicate keys, dbt marts and tests; monthly spot price vs El Niño index r = 0.51 | Python · Delta Lake · dbt-duckdb · Dagster · Redpanda/Kafka |
| [**secop-procurement-graph**](https://github.com/maxtrosy/secop-procurement-graph) · [results](https://github.com/maxtrosy/secop-procurement-graph#results-from-the-reproducible-run-2026-12-05) | Red-flag analytics on Colombian public procurement (SECOP II, Atlántico 2019+): 188,813 contracts through incremental Socrata loads, dbt marts and SCD2 snapshots, a Neo4j graph of 50,375 entities/contractors with PageRank, Louvain and Node Similarity, Benford/HHI statistics and Benjamini-Hochberg FDR control; natural-person IDs pseudonymized. Statistical signals for review, not accusations | Python · PostgreSQL · dbt · Neo4j GDS · Airflow · FastAPI · Streamlit |
| **ARKAD V3** · [live](https://arkad.openlab.uninorte.edu.co/) · [backend](https://github.com/djromerom/gamerlab_back_2295_2) · [frontend](https://github.com/djromerom/gamerlab_front_2295_2) | Institutional platform in production for Uninorte's Feria Gamer. 22 merged PRs: juror module end to end, ranking tie-breaker, idempotent likes, auto-refreshing tracking panel | NestJS · TypeScript · Prisma · PostgreSQL · Jest · React 19 |
| [**internship-lifecycle-platform**](https://github.com/maxtrosy/internship-lifecycle-platform) · [demo](https://internship-lifecycle-platform.vercel.app) | Team project: modular monolith for the internship lifecycle, Argon2id auth, RBAC, audit trail | FastAPI · React · PostgreSQL · Playwright |
| [**Actividad_Microservicios**](https://github.com/maxtrosy/Actividad_Microservicios) | Web platform that packages user code into Docker containers and exposes it as HTTP microservices | Python · Docker |
| [**mpi-word-counting-lab**](https://github.com/maxtrosy/mpi-word-counting-lab) | Parallel word counting over a text corpus with MPI, comparing static vs size-balanced distribution | Python · mpi4py · Bash |
| [**sistema-operativo-simulado**](https://github.com/maxtrosy/sistema-operativo-simulado) | OS simulator: processes, CPU scheduling algorithms, memory management, unit tests | Python |
| [**grafo-algoritmos-web**](https://github.com/maxtrosy/grafo-algoritmos-web) | Step-by-step animation of BFS, DFS, Dijkstra, Prim and Kruskal (union-find) on a weighted adjacency matrix | React · Vite · vis-network · Flask |

```console
zahir@maxtrosy:~$ tree ~/stack -L 1
```

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)

```console
zahir@maxtrosy:~$ cat /etc/certifications
```

```text
[ok] OCI Certified Architect Associate ........... Oracle               2026
[ok] OCI Certified Foundations Associate ......... Oracle               2026
[ok] Multicloud Certified Foundations Associate .. Oracle               2026
[ok] Applied Skills: Azure Container Apps ........ Microsoft            2026
[ok] Applied Skills: AI on Azure PostgreSQL ...... Microsoft            2026
[ok] dbt Fundamentals ............................ dbt Labs             2026
[ok] Apache Kafka Fundamentals Accreditation ..... Confluent            2026
[ok] Generative AI Fundamentals Accreditation .... Databricks           2026
[ok] Neo4j Certified Professional ................ Neo4j GraphAcademy   2026
[ok] Neo4j Graph Data Science Certification ...... Neo4j GraphAcademy   2026
[ok] Software Engineer + SQL (Advanced) .......... HackerRank           2026
[ok] Cloud Fundamentals .......................... Atlassian            2026
[ok] Claude Code in Action · Claude API .......... Anthropic Academy    2026
[ok] EF SET English C2 Proficient (86/100) ....... EF                   2026
[..] DP-700 Fabric Data Engineer Associate ....... Microsoft            in progress
```

Verification links for every credential: [maxtrosy.github.io/#certs](https://maxtrosy.github.io/#certs)

```console
zahir@maxtrosy:~$ systemctl status github
```

<p>
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=maxtrosy&theme=tokyonight" alt="GitHub stats" />
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=maxtrosy&theme=tokyonight" alt="Repositories per language" />
  <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=maxtrosy&theme=tokyonight" alt="Most commit language" />
</p>
<p>
  <img src="https://streak-stats.demolab.com?user=maxtrosy&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

```console
zahir@maxtrosy:~$ ping zahir
```

[![LinkedIn](https://img.shields.io/badge/LinkedIn-zahiracosta-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/zahiracosta)
[![Email](https://img.shields.io/badge/Email-zacostadelaasuncion%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:zacostadelaasuncion@gmail.com)

```console
zahir@maxtrosy:~$ echo $STATUS
open to junior backend / data / full-stack roles · remote from Colombia
```
