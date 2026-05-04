# SIWES 2026 — Kingsley Ihemelandu

> *"I engineer systems. Mental, financial, technical, physical."*

Six months of deliberate growth — documented publicly, built seriously.

**Duration:** May 4 – October 2026
**Location:** IT Consortium, Accra, Ghana
**Degree:** Systems Engineering, University of Lagos (Year 4)

---

## The Mission

This is not a typical SIWES logbook. It is a public record of six months of intentional, structured growth across five technical domains — with real projects, real infrastructure, and real depth.

The goal: walk out of these six months credible as a Systems Engineer who can build, deploy, secure, and run production systems end to end. Mid-level minimum across every domain covered.

---

## Technical Arc

| Phase | Weeks | Domain | Focus |
|---|---|---|---|
| Phase 1 | 1–6 | DevOps & Cloud | Infrastructure, automation, deployment |
| Phase 2 | 7–14 | AI / ML & MLOps | Models, pipelines, production AI systems |
| Phase 3 | 15–20 | Cybersecurity | Ethical hacking, pen testing, hardening |
| Phase 4 | 21–24 | Integration | Polish, launch, portfolio, open source |

**Embedded systems** runs as a thread woven throughout all four phases — not a dedicated phase.

---

## Repository Structure

```
siwes-2026/
├── README.md
├── logs/                   # Daily logs — what I did, learned, built
│   ├── week-01/
│   │   ├── day-01-mon.md
│   │   ├── day-02-tue.md
│   │   ├── day-03-wed.md
│   │   ├── day-04-thu.md
│   │   └── day-05-fri.md
│   └── ...
├── projects/               # Projects built during SIWES
│   └── ...
└── weekly-reviews/         # Sunday reflections — honest and written
    ├── week-01.md
    └── ...
```

---

## Phase 1 — DevOps & Cloud Infrastructure
### Weeks 1–6 · May 4 – June 14

#### What This Phase Is About

Before you can deploy AI systems, secure infrastructure, or build production products — you need to understand the ground they run on. Phase 1 is that ground. Linux, containers, automation, cloud infrastructure, and Infrastructure as Code. By the end of Week 6, any application I build can be deployed to production reliably, automatically, and reproducibly.

---

#### Week 1 — Linux Fundamentals

The operating system is the foundation of everything. This week is about becoming genuinely at home in the terminal — not just knowing commands, but understanding what the OS is actually doing.

**Concepts to cover:**
- Linux filesystem hierarchy — what lives where and why (`/etc`, `/var`, `/home`, `/usr`, `/bin`, `/tmp`)
- Navigation and file management — `pwd`, `ls`, `cd`, `mkdir`, `rm`, `cp`, `mv`, `touch`
- Reading files — `cat`, `less`, `head`, `tail`, `grep`
- File permissions — `chmod`, `chown`, `chgrp`, users and groups
- Process management — `ps`, `top`, `htop`, `kill`, `systemd`, `systemctl`, `journalctl`
- Networking basics — `ifconfig`, `ip`, `ping`, `netstat`, `ss`, `curl`, `ssh`
- Shell scripting — variables, conditionals, loops, functions, cron jobs
- Environment variables, PATH, and how the shell finds commands

**What I must understand by end of week:**
- What happens when I type a command and press Enter
- How permissions actually control access
- How processes are created, managed, and terminated
- How to write a bash script that automates a real task
- How to schedule tasks with cron

**Practice rule:** Terminal only this week. No GUI file managers. Everything through the command line.

---

#### Week 2 — Docker & Containers

Containers solve the "works on my machine" problem permanently. This week changes how I think about shipping software.

**Concepts to cover:**
- What containers are — how they differ from virtual machines
- Docker architecture — client, daemon, registry
- Images vs containers — the distinction
- Writing Dockerfiles — `FROM`, `RUN`, `COPY`, `WORKDIR`, `EXPOSE`, `ENV`, `CMD`, `ENTRYPOINT`
- Layer caching — why instruction order matters
- Multi-stage builds — keeping production images small
- Docker networking — bridge, host, overlay, container-to-container communication
- Volumes and bind mounts — persistent data
- Docker Compose — orchestrating multi-container applications
- `.dockerignore` — what to exclude and why

**What I must understand by end of week:**
- How to containerize any application
- How containers communicate with each other
- How data persists across container restarts
- How to bring up an entire application stack with one command

---

#### Week 3 — Git Mastery & CI/CD Pipelines

I know Git. This week I understand it — and then make it do my deployments automatically.

**Concepts to cover:**
- Git internals — objects, blobs, trees, commits, how branches actually work
- Advanced Git — `rebase`, `cherry-pick`, `bisect`, `reflog`, `stash`
- Branching strategies — GitFlow, trunk-based development
- What makes a good pull request
- Branch protection rules
- Semantic versioning — `MAJOR.MINOR.PATCH`
- GitHub Actions — triggers, jobs, steps, runners, secrets, artifacts
- CI pipelines — automated testing, linting, building on every push
- CD pipelines — automated deployment on successful builds
- Deployment strategies — rolling, blue-green, canary
- Rollback strategies

**What I must understand by end of week:**
- What Git is actually doing under the hood
- How to set up a pipeline that tests, builds, and deploys without touching a server manually
- How to recover from any Git mistake using reflog

---

#### Week 4 — Cloud Fundamentals (AWS)

Everything moves to the cloud. This week I learn to provision and manage real infrastructure on AWS.

**Concepts to cover:**
- AWS global infrastructure — regions, availability zones
- IAM — users, groups, roles, policies, principle of least privilege
- EC2 — virtual machines, instance types, AMIs, key pairs, security groups, EBS
- S3 — object storage, buckets, permissions, presigned URLs, static hosting
- RDS — managed PostgreSQL, automated backups, multi-AZ
- ElastiCache — managed Redis
- ECR — container image registry
- ECS + Fargate — running containers on AWS
- VPC — virtual networks, public/private subnets, internet gateway, NAT, route tables
- Load balancers — ALB, target groups
- CloudWatch — logs, metrics, alarms, dashboards
- Route53 — DNS management
- ACM — SSL certificates

**What I must understand by end of week:**
- How to architect a production-ready application on AWS
- How traffic flows from a user's browser to my application and back
- How to keep secrets out of code and environments secure
- What everything costs and how to stay within free tier

---

#### Week 5 — Infrastructure as Code (Terraform)

Manual clicking in the AWS console doesn't scale and can't be version controlled. This week I write infrastructure the right way.

**Concepts to cover:**
- What Infrastructure as Code means and why it matters
- Terraform architecture — providers, resources, state, plan, apply
- HCL syntax — resources, variables, outputs, locals, data sources
- Managing state — local vs remote state (S3 + DynamoDB locking)
- Modules — reusable infrastructure components
- Workspaces — managing multiple environments (staging, production)
- Implicit and explicit dependencies between resources
- `terraform fmt`, `terraform validate`, `terraform plan`, `terraform apply`, `terraform destroy`
- Idempotency — what it means and why it matters

**What I must understand by end of week:**
- How to define my entire cloud infrastructure in code
- How to destroy and rebuild everything reproducibly
- How to manage separate staging and production environments

---

#### Week 6 — Monitoring, Security Hardening & Phase Project

The final week ties everything together and delivers the Phase 1 senior project.

**Concepts to cover:**
- The three pillars of observability — metrics, logs, traces
- What to monitor — CPU, memory, latency, error rate, database connections
- Structured logging — log levels, what to log and what not to
- Alerting — thresholds, who gets notified, how
- Security hardening — principle of least privilege applied everywhere
- Secrets management — AWS Secrets Manager, nothing hardcoded
- SSL/TLS — how certificates work, HTTPS everywhere
- Docker image vulnerability scanning
- SSH hardening — key-based auth only
- Auto scaling — scaling up under load, scaling down to save cost
- Architecture diagrams and runbooks — documentation as engineering

**What I must understand by end of week:**
- How to know my application is healthy before users tell me it's broken
- How to audit an infrastructure deployment for security issues
- How to document infrastructure so anyone can understand and operate it

---

#### Phase 1 Embedded Thread — ESP32 + Cloud

Running alongside the main phase:
- ESP32 reading sensor data
- MQTT protocol publishing to a broker
- Backend service storing data
- Real-time dashboard displaying it
- Deployed on Phase 1 infrastructure

---

#### Phase 1 Exit Checklist

By end of Week 6 I can:
- [ ] Navigate Linux confidently with no hesitation
- [ ] Write bash scripts that automate real operational tasks
- [ ] Containerize any application with an optimized Docker image
- [ ] Write docker-compose for multi-service stacks
- [ ] Build complete CI/CD pipelines with GitHub Actions from scratch
- [ ] Provision EC2, RDS, ElastiCache, ECR, ECS, VPC on AWS
- [ ] Write Terraform that destroys and rebuilds everything reproducibly
- [ ] Monitor applications with CloudWatch — metrics, logs, alarms
- [ ] Harden a deployment against common security vulnerabilities
- [ ] Explain every layer of the infrastructure stack clearly

---

#### Phase 1 Key Terminologies

`kernel` `daemon` `process` `PID` `stdin/stdout/stderr` `cron` `symlink` `inode` `chmod` `chown` `systemd` `pipe` `redirect` `grep` `awk` `sed`

`TCP/UDP` `OSI model` `IP address` `subnet` `CIDR` `NAT` `DNS` `port` `socket` `firewall` `SSH` `TLS/SSL` `HTTP/HTTPS`

`image` `container` `Dockerfile` `layer` `registry` `volume` `bind mount` `multi-stage build` `container runtime`

`pipeline` `runner` `artifact` `trigger` `webhook` `blue-green deployment` `canary deployment` `rollback` `semantic versioning`

`region` `availability zone` `VPC` `subnet` `security group` `IAM` `EC2` `S3` `RDS` `ECR` `ECS` `Fargate` `CloudWatch` `Route53` `ACM` `ALB` `Auto Scaling`

`provider` `resource` `state` `idempotent` `infrastructure drift` `remote state` `workspace` `module`

`observability` `metrics` `logs` `traces` `SLA` `SLO` `SLI` `latency` `throughput` `error rate` `principle of least privilege`

---

## Phase 2 — AI, Machine Learning & MLOps
### Weeks 7–14 · June 15 – August 9

#### What This Phase Is About

Most engineers who "do AI" stop at notebooks. Models trained in Colab, never deployed, never monitored, never maintained. Phase 2 goes further — the full ML lifecycle from data to production. By the end of Week 14 I can train, version, deploy, and monitor machine learning models in production systems that actually run.

---

#### Week 7–8 — ML Fundamentals (Properly)

**Concepts to cover:**
- Mathematics that actually matters — linear algebra (vectors, matrices, dot products), calculus (gradients, chain rule), statistics (distributions, Bayes theorem, probability)
- Supervised, unsupervised, and reinforcement learning — the actual differences
- The full ML workflow — data → features → model → evaluation → iteration
- Regression, classification, clustering — implement from scratch in NumPy first
- Train/validation/test split — why all three exist
- Overfitting, underfitting, bias-variance tradeoff
- Evaluation metrics — accuracy, precision, recall, F1, ROC-AUC, RMSE — when to use which
- Scikit-learn — but understanding what it's doing under the hood
- Feature engineering — what it is and why it matters more than model choice

**What I must understand by end of week 8:**
- What gradient descent is actually doing geometrically
- Why a model can be 99% accurate and still be wrong
- How to evaluate whether a model is actually useful, not just accurate

---

#### Weeks 9–10 — Deep Learning & Neural Networks

**Concepts to cover:**
- Neural network architecture — layers, neurons, weights, biases, activations
- Why deep learning works — representation learning
- CNNs — how image recognition actually works, convolutions, pooling
- RNNs and LSTMs — sequence modeling, vanishing gradient problem
- Transformers — attention mechanism, self-attention, why they replaced RNNs
- Transfer learning — fine-tuning pretrained models, why it works
- PyTorch — tensors, autograd, training loops, optimizers
- Hugging Face — models, tokenizers, datasets, pipelines

**What I must understand by end of week 10:**
- How a transformer's attention mechanism works mathematically
- Why transfer learning is almost always better than training from scratch
- How to write a complete PyTorch training loop from scratch

---

#### Weeks 11–12 — LLMs, RAG & Agents

**Concepts to cover:**
- How LLMs work — transformer architecture at scale
- Prompt engineering — system prompts, few-shot learning, chain of thought
- Fine-tuning LLMs — LoRA, QLoRA on open models (Mistral, LLaMA)
- Embeddings — what they are, why they capture semantic meaning
- Vector databases — Pinecone, Weaviate, pgvector
- Retrieval Augmented Generation — chunking, embedding, retrieval, context injection
- LLM agents — tool use, multi-step reasoning, memory, ReAct pattern
- LangChain and LlamaIndex — when to use and when to avoid them
- Hallucination — why it happens and how to mitigate it

**What I must understand by end of week 12:**
- How RAG is fundamentally different from fine-tuning and when to use each
- How an LLM agent decides what tool to call and why
- How vector similarity search actually works under the hood

---

#### Weeks 13–14 — MLOps: Taking Models to Production

**Concepts to cover:**
- Experiment tracking — MLflow or Weights & Biases, logging runs, comparing experiments
- Model registry — versioning, staging, production promotion workflow
- Model serving — FastAPI, TorchServe, ONNX export and runtime
- Data versioning — DVC
- Feature stores — what they are and when they matter
- Data drift and concept drift — how models degrade in production
- Model monitoring — tracking prediction quality over time
- A/B testing models — shadow deployment, traffic splitting
- Automated retraining pipelines — triggers, scheduling
- Deploying on Phase 1 infrastructure — connecting ML to real DevOps

**What I must understand by end of week 14:**
- The full MLOps lifecycle end to end
- The difference between a data scientist's notebook and a production ML system
- How to know when a deployed model is starting to fail

---

#### Phase 2 Embedded Thread — Edge AI

- Run YOLOv8 on Raspberry Pi or Jetson Nano
- Model quantization for edge deployment
- Real-time inference without cloud dependency
- Optional: stream results to Phase 1 cloud dashboard

---

#### Phase 2 Exit Checklist

By end of Week 14 I can:
- [ ] Explain gradient descent, backpropagation, and attention mechanism clearly
- [ ] Train and evaluate ML models beyond just accuracy metrics
- [ ] Write a complete PyTorch training loop from scratch
- [ ] Build a RAG pipeline from document ingestion to response generation
- [ ] Fine-tune an open LLM with LoRA/QLoRA
- [ ] Track experiments with MLflow — every run logged
- [ ] Serve a model via FastAPI with proper versioning
- [ ] Monitor a deployed model for drift and degradation
- [ ] Deploy a full ML system on the infrastructure I built in Phase 1

---

#### Phase 2 Key Terminologies

`gradient descent` `learning rate` `epoch` `batch` `loss function` `activation function` `backpropagation` `feature engineering` `normalization` `regularization` `cross-validation` `hyperparameter` `overfitting` `underfitting`

`tensor` `autograd` `optimizer` `Adam` `SGD` `dropout` `batch normalization` `attention` `self-attention` `embedding` `tokenizer` `fine-tuning` `pretrained model` `checkpoint`

`LLM` `token` `context window` `temperature` `top-p` `RAG` `vector similarity` `cosine similarity` `LoRA` `QLoRA` `quantization` `PEFT` `agent` `tool use` `hallucination` `grounding`

`experiment tracking` `model registry` `model versioning` `data drift` `concept drift` `feature store` `serving latency` `ONNX` `shadow deployment` `retraining trigger`

---

## Phase 3 — Cybersecurity & Ethical Hacking
### Weeks 15–20 · August 10 – September 20

#### What This Phase Is About

Security hits differently when you already understand infrastructure and systems deeply. You know what you're attacking because you built it. Phase 3 goes offensive first — think like an attacker, understand how systems break — then defensive: harden everything built in Phases 1 and 2. By the end I can conduct a penetration test, write a formal security report, and harden production infrastructure against real threats.

---

#### Weeks 15–16 — Offensive Mindset & Web Security

**Concepts to cover:**
- The attacker methodology — recon, enumeration, exploitation, post-exploitation, reporting
- OWASP Top 10 — hands-on exploitation of each, not just reading about them
- SQL injection — manual exploitation and automated (sqlmap)
- Cross-site scripting — stored, reflected, DOM-based
- Broken authentication — session hijacking, JWT attacks, token manipulation
- IDOR — insecure direct object reference
- SSRF — server-side request forgery
- XXE — XML external entity injection
- CSRF — cross-site request forgery
- Burp Suite — intercepting, modifying, replaying HTTP requests
- TryHackMe — Web Fundamentals and OWASP Top 10 learning paths

**What I must understand by end of week 16:**
- How each OWASP Top 10 vulnerability actually works at the HTTP level
- How to use Burp Suite to intercept and manipulate any web request
- How to identify an attack surface given a web application

---

#### Weeks 17–18 — Network Security & Penetration Testing

**Concepts to cover:**
- Network fundamentals for attackers — TCP handshake, packet structure, protocols
- Port scanning — Nmap, service detection, OS fingerprinting, scan types
- Packet analysis — Wireshark, reading and interpreting network traffic
- Man-in-the-middle attacks — ARP spoofing, SSL stripping
- Password attacks — hashcat, john the ripper, rainbow tables, wordlists
- Metasploit framework — modules, payloads, listeners, sessions
- Privilege escalation — Linux techniques, SUID binaries, sudo misconfigs
- Post-exploitation — persistence, lateral movement, data exfiltration concepts
- HackTheBox — easy machines, progressing toward medium
- CTF competitions — enter at least 2, write public writeups

**What I must understand by end of week 18:**
- How to conduct a full network reconnaissance
- How privilege escalation actually works on a Linux system
- How to read a packet capture and identify anomalies

---

#### Weeks 19–20 — Defensive Security & Hardening

**Concepts to cover:**
- Security audit methodology — how to audit your own systems
- Firewall rules — principle of least privilege for network access
- Secrets rotation — automated rotation strategies
- Vulnerability scanning — running scanners against your own infrastructure
- SIEM concepts — what Security Information and Event Management does
- Log analysis — finding anomalies, indicators of compromise
- Incident response — detection, containment, eradication, recovery, lessons learned
- Threat modeling — STRIDE framework, identifying what could go wrong before it does
- Secure coding practices — input validation, parameterized queries, output encoding
- Hardening the Phase 1 and Phase 2 deployments

**What I must understand by end of week 20:**
- How to think about security before building, not after
- How to detect that you've been breached
- How to respond to an incident systematically

---

#### Phase 3 Embedded Thread — Hardware Security

- Firmware analysis fundamentals
- UART and JTAG interfaces — what they are and why attackers care
- Secure boot concepts
- Common embedded vulnerabilities — hardcoded credentials, unencrypted storage

---

#### Phase 3 Exit Checklist

By end of Week 20 I can:
- [ ] Exploit all OWASP Top 10 vulnerabilities in a lab environment
- [ ] Use Burp Suite fluently for web application testing
- [ ] Conduct network reconnaissance with Nmap and Wireshark
- [ ] Escalate privileges on a compromised Linux system
- [ ] Complete HackTheBox easy machines independently
- [ ] Audit and harden production infrastructure
- [ ] Write a formal penetration test report with findings and remediation
- [ ] Have at least 2 CTF competitions completed with writeups

---

#### Phase 3 Key Terminologies

`attack surface` `vulnerability` `exploit` `payload` `injection` `XSS` `CSRF` `IDOR` `SSRF` `XXE` `authentication bypass` `session hijacking` `JWT attack` `Burp Suite` `fuzzing` `enumeration` `OSINT`

`port scan` `banner grabbing` `service fingerprinting` `CVE` `CVSS` `reverse shell` `bind shell` `privilege escalation` `lateral movement` `persistence` `C2` `ARP spoofing` `hash` `salt` `rainbow table` `brute force`

`SIEM` `IDS` `IPS` `WAF` `zero trust` `principle of least privilege` `defense in depth` `threat modeling` `STRIDE` `incident response` `forensics` `anomaly detection` `patch management`

---

## Phase 4 — Integration Sprint
### Weeks 21–24 · September 21 – October 19

#### What This Phase Is About

Consolidation, polish, and launch. Everything built across three phases gets documented, open-sourced where appropriate, and packaged into a coherent portfolio. Writing, recording, and applying happen here.

---

#### What To Do

**Technical:**
- Polish all three phase projects — production-ready, fully documented
- Open-source the best work with proper READMEs and architecture diagrams
- Fill any gaps identified across the three phases
- Begin groundwork on BTP (Big Tech Prep platform) — the full stack is now available to build it properly

**Writing:**
- 3 Medium technical articles — one per phase
- SIWES retrospective — what I built, what I learned, what I'd do differently
- Update portfolio site — kijuchihe.vercel.app — with everything built

**Content:**
- Growth Podcast episode on the SIWES journey
- LinkedIn posts documenting the work — Spectroniq content strategy

**Applications:**
- Apply to roles across all four stacks — DevOps, ML Engineer, Software Engineer, Security
- The projects are the portfolio — show don't tell

---

## Embedded Systems Thread (All Phases)

| Phase | Project | Concepts |
|---|---|---|
| Phase 1 | ESP32 + MQTT + Cloud Dashboard | MQTT, IoT, cloud connectivity, telemetry |
| Phase 2 | Edge AI on Hardware | Model quantization, TensorRT, ONNX Runtime, edge inference |
| Phase 3 | Hardware Security | Firmware analysis, UART/JTAG, secure boot, embedded CVEs |

---

## Problem Solving & Critical Thinking (All Phases)

Running throughout all 6 months:

**LeetCode cadence:** 3 problems per week — Monday, Wednesday, Friday.
- Phase 1: Arrays, Strings, HashMaps
- Phase 2: Trees, Graphs, Dynamic Programming basics
- Phase 3: Graphs, Backtracking, System Design questions

**The 20-minute rule:** Struggle genuinely for 20 minutes before looking anything up. The discomfort is the training.

**Post-build reflection:** After every project — what would break this? What would I do differently? What do I understand now that I didn't at the start?

**Platforms:** LeetCode · NeetCode.io · TryHackMe · HackTheBox

---

## Daily Log Format

```markdown
# Day XX — [Weekday], [Date]

## At IT Consortium
- What I worked on
- What I learned
- Who I talked to / what they taught me

## Evening Study
- Topic covered
- What clicked
- What's still fuzzy

## One Thing
The single most valuable thing from today.

## Tomorrow
What I'm picking up from where I stopped.
```

---

## Weekly Review Format

```markdown
# Week XX Review — [Date Range]

## What I built
## What I learned
## What's still fuzzy
## Where I showed up well
## Where I didn't
## What next week needs from me
```

---

## The Exit Profile — October 2026

**Technically:** A systems engineer who can build, deploy, secure, and run production systems end to end — across software, cloud infrastructure, AI/ML, cybersecurity, and embedded systems.

**Credible for:** Software Engineer · DevOps Engineer · ML Engineer · Security Engineer · Embedded Engineer

**The through-line:** One engineer who can see the entire stack — from silicon to cloud, from model to infrastructure, from attack to defense.

---

## The Only Question That Matters Daily

> *Is today's version of me moving toward or away from the man I said I'd become?*

---

*Started May 4, 2026 · IT Consortium, Accra, Ghana*
*Updated continuously.*
