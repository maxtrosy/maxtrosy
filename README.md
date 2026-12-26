<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/header-light-mobile.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
  <img src="assets/header-light.png" width="846" alt="I build back-end services and data pipelines in Python, and I measure how well they work. Beside it, a map of the street intersections with crashes in Barranquilla and five response units placed by an optimizer.">
</picture>

I am in the fourth year of two degrees, Systems Engineering and Mathematics, at Universidad del Norte in Barranquilla, Colombia (UTC-5). Spanish is my first language and my English is C2.

**Open to junior remote roles in back end, Python or data.**

[Portfolio](https://maxtrosy.github.io) · [CV (PDF)](https://maxtrosy.github.io/assets/cv/Zahir_Acosta_De_La_Asuncion_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/zahiracosta) · [Email](mailto:zacostadelaasuncion@gmail.com) · [Portafolio en español](https://maxtrosy.github.io/es/)

## Five projects, with their results and limits

### [Nido, live earthquake detection](https://github.com/maxtrosy/nido-realtime-seismic)

Can one small server find Colombia's earthquakes on its own, from the raw signal of public seismometers? Nido listens to 32 stations, works out where and when each earthquake happened, and shows it on a [live map](https://maxtrosy.github.io/nido-realtime-seismic/). Tested on 50 past earthquakes that were not used for tuning, it **detected 40 and placed them a median of 20 km from the USGS position**.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/quakes-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/quakes-light-mobile.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/quakes-dark.png">
  <img src="assets/quakes-light.png" width="846" alt="Map of Colombia and its neighbors with the 50 earthquakes of the test at their USGS position, 40 detected and 10 missed, and the seismic stations that Nido listens to.">
</picture>

It survives being killed at any moment: after 8 forced stops, the output was identical to an uninterrupted run. Earthquakes that overlap are its main weakness, and it does not estimate magnitude. This is a study project, not an early-warning system.

Python, Redpanda (Kafka API), NumPy, SciPy, SQLite, Docker Compose, Terraform, Azure · [Test results](https://github.com/maxtrosy/nido-realtime-seismic#results)

### [Crash-response optimizer](https://github.com/maxtrosy/baq-crash-response-optimizer)

Where should five response units wait to reach most road crashes in Barranquilla within four minutes? That is the map at the top. On crashes the model had never seen, the optimized positions cover **76–81% of the weighted demand**, against 36–43% for random ones.

A simple greedy heuristic does just as well. The integer program adds proof that no other set of candidate sites does better on the data it was fitted to.

Python, PostgreSQL/PostGIS, dbt, OSMnx, SciPy/HiGHS · [Full results](https://github.com/maxtrosy/baq-crash-response-optimizer/blob/main/docs/results.md)

### [Power-market lakehouse](https://github.com/maxtrosy/co-power-market-lakehouse)

What happens to Colombia's electricity price when El Niño arrives? Almost twelve years of market data, **618,265 events with no duplicate keys**, show it rising with the climate index once inflation is removed (r = 0.58). The second most expensive month still fell in a neutral phase, so this is a description and not a causal claim.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/price-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/price-light-mobile.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/price-dark.png">
  <img src="assets/price-light.png" width="846" alt="Line chart of the monthly spot price of electricity in Colombia from 2015 to 2026, in constant pesos, with El Niño periods shaded. The highest peak, 2,060 COP per kWh in October 2015, is inside one. The second, 1,721 in October 2024, is outside them.">
</picture>

My first demand forecast lost to repeating the previous week. The current one looks a week ahead with a 2.2% error, against 3.4% for that repetition. Splitting the Delta table by year instead of by day also cut a full build from 45 minutes to 15 seconds.

Python, Delta Lake, dbt, DuckDB, Dagster, Kafka replay · [Results from a real run](https://github.com/maxtrosy/co-power-market-lakehouse#results-from-a-real-run)

### [SECOP procurement graph](https://github.com/maxtrosy/secop-procurement-graph)

Which patterns in **188,813 public contracts** deserve a second look, without accusing anyone? Each of 61 public entities goes through a binomial test, corrected for testing them all at once. Eight differ from the 50% single-bidder reference, and only two are above it.

Personal IDs are replaced on arrival. A signal is a reason to review, not evidence of wrongdoing.

Python, PostgreSQL, dbt, Neo4j GDS, Airflow, FastAPI, Streamlit · [Statistical results](https://github.com/maxtrosy/secop-procurement-graph#results-from-the-reproducible-run-2026-12-05)

### [AquaGuardian v2](https://github.com/maxtrosy/aquaguardian-v2)

A deployed web app for fish farms: they log the water quality of each pond and get an alert when a reading is abnormal. The API has **51 endpoints and 198 automated tests** that run on every change to the main branch.

Production answers with rules. The neural network runs locally, was trained on synthetic data, and has not been validated with real ponds.

FastAPI, PostgreSQL, SQLAlchemy, React, TypeScript, PyTorch, Docker · [Open the app](https://aquaguardian-v2.vercel.app) · [API docs](https://aquaguardian-api-cz91.onrender.com/docs) (the first request can take a minute)

## Work with other people

- **Outlier**, paid contract, June to October 2026. I evaluated AI-generated code against rubrics and designed tests to find where models fail, mostly in Python.
- **ARKAD V3**, volunteer at OpenLab, Universidad del Norte, first half of 2026. Platform that registers and grades the university's game fair, built by a Scrum team of about 11. 22 of my pull requests were merged: [5 in the back end](https://github.com/djromerom/gamerlab_back_2295_2/pulls?q=is%3Apr+author%3Amaxtrosy+is%3Amerged) and [17 in the front end](https://github.com/djromerom/gamerlab_front_2295_2/pulls?q=is%3Apr+author%3Amaxtrosy+is%3Amerged). NestJS, Prisma, PostgreSQL, React. [Live site](https://arkad.openlab.uninorte.edu.co/)
- [**Internship Lifecycle Platform**](https://github.com/maxtrosy/internship-lifecycle-platform), academic team project. Manages internships from posting to closure, with access by role and an audit trail. FastAPI, React, PostgreSQL. [Demo](https://internship-lifecycle-platform.vercel.app)

## Tools

Besides the stacks above: Alembic, pytest, Jest, Playwright, Docker Compose and GitHub Actions. Every day, Linux, Git and agentic coding with Claude Code.

## Certifications

- [Microsoft Certified: Fabric Data Engineer Associate](https://learn.microsoft.com/api/credentials/share/en-us/ZahirAcostadelaAsuncion-6958/3595E7BB9036ED20?sharingId=18F3B7C0BF52B0CC) (exam DP-700)
- [Oracle Cloud Infrastructure Architect Associate](https://catalog-education.oracle.com/pls/certview/sharebadge?id=762EDF06BCF0C3BF43F12414A43D401931B919DDAC6BAC0819AE3EF1323235A3)
- [Neo4j Certified Professional](https://graphacademy.neo4j.com/c/3ac95cec-7105-4b88-be39-d0b405de80db/) and [Graph Data Science](https://graphacademy.neo4j.com/c/d4722561-b612-4bc2-9a67-33b83f204b1b/)
- HackerRank [Software Engineer](https://www.hackerrank.com/certificates/7c0901412b3b) and [SQL (Advanced)](https://www.hackerrank.com/certificates/a2c3a84c25d9)

[The rest, each with its verification link](https://maxtrosy.github.io/#certs)
