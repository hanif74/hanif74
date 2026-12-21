# Hanif Farahnak

**Senior Full-Stack Engineer · Distributed Systems · Applied AI & Data Science**

[LinkedIn](https://www.linkedin.com/in/hanif-farahnak) · [Engineering](#engineering) · [AI and data science](#ai-and-data-science) · [Projects](#more-projects) · [Credentials](#credentials)

I’ve spent 20+ years building and running software. I started in e-learning, managed networks, founded IT LAND, and worked on everything from customer-facing web applications to the software that collects data at the edge.

My recent work connects distributed systems and machine learning. I’ve written Go code that turns raw network readings into usable metrics, built AI tools that interpret device definitions, and benchmarked how quickly a knowledge base can retrieve information.

Most of my professional code is private. These are selected examples from my engineering work, prototypes, and experiments.

## Engineering

### From network devices to live metrics

I used to manage routers, switches, and firewalls. Years later, I found myself writing software to discover and monitor those same kinds of devices.

One challenge was that different manufacturers organize their readings differently. I wrote a **Go plugin for Telegraf** that reconstructs SNMP tables and applies device-specific transformations at the edge. I also built an AI-assisted pipeline that reads device definitions (MIBs) and generates structured metrics for onboarding new hardware.

For deployment, I used hash-based sharding to divide collection work across containers running on Kubernetes.

### Messaging, streaming, and full-stack development

On an SMS platform, I worked on both sides of message delivery. Customers used an API to send messages and a dashboard to track delivery. Behind the scenes, Kafka carried real-time notifications between services. I also built APIs for video processing and encrypted streaming, and a monitoring platform for tracking service availability and performance.

My full-stack work includes modernizing Laravel applications with automated tests, designing REST and GraphQL integrations, and building web interfaces in React and Vue. At IT LAND, I built a multi-tenant platform for managing learning environments across Canadian colleges.

### Infrastructure and deployment

I’ve managed Linux servers and automated application deployments on AWS. For an Azure Kubernetes Service deployment, I designed how Terraform would provision infrastructure, Helm would package applications, and Argo CD would deploy changes. I used workload identity and Azure Key Vault in the design so services could access secrets without embedding credentials in application code.

## AI and data science

For nearly 18 months, I’ve been working on data science projects alongside software engineering. I’m currently pursuing the **MITx MicroMasters Program in Statistics and Data Science**.

### Benchmarking vector search for an IoT knowledge base

I built a Python benchmark to compare **Milvus and Qdrant** under the same workload. I checked the nearest neighbors returned by each database against an exact search, then measured throughput, latency, and memory use as the index grew.

### Machine learning experiments

I worked with a TF-IDF and logistic regression baseline and a fine-tuned DistilBERT model for sentiment analysis on IMDb reviews. I tracked parameters and metrics in **MLflow**. I also built training and evaluation scripts for named entity recognition.

### Research assistants and retrieval

I built a research assistant that breaks a question into smaller searches, runs them in parallel, and combines the findings into an answer with citations. I worked on model routing, evaluation, and feedback collection so I could examine how the system arrived at an answer.

Other projects include a searchable knowledge base for technical documentation, a virtual coach that retrieves material during multi-step conversations, and a multi-tenant platform for Telegram AI assistants.

## More projects

| Project | What I worked on |
| --- | --- |
| Transportation mapping | Extracting intersections from OpenStreetMap, validating lane geometry, and generating map messages for vehicle-to-infrastructure communication. |
| Geometric pattern generation | Turning a site boundary and a text prompt into a tile layout, with Django and Celery handling generation jobs in the background. |
| Language learning | Prototyping an English, French, and Persian dictionary with reusable lookup results, a personal vocabulary library, and flashcard review. |
| Computer vision | Integrating two face recognition engines into a Django application to explore different approaches to identity matching. |

## Tools I use

| Area | Tools |
| --- | --- |
| Backend | Python, Go, PHP, TypeScript, FastAPI, Django, Laravel, NestJS |
| Web | JavaScript, React, Next.js, Vue, Nuxt, Angular |
| Data systems | PostgreSQL, PostGIS, MySQL, Redis, TimescaleDB, Kafka |
| Machine learning and retrieval | scikit-learn, Transformers, TensorFlow, MLflow, Milvus, Qdrant |
| Infrastructure | Linux, Docker, Kubernetes, Terraform, Helm, Argo CD, AWS, Azure |

## Credentials

- **Microsoft Certified: Azure AI Engineer Associate**
- **ISC2 Certified in Cybersecurity (CC)**
- Machine Learning with Python, MIT
- Databricks credentials in generative AI development, deployment, and monitoring
- MBA in Information Technology Management
- BSc in Computer Engineering

