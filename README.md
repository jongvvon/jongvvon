### Hi, I'm Jongwon (Miles) Jang 👋

Infrastructure engineer running 24/7 production systems (500+ servers, 10+ database engines), moving toward **DevOps / SRE**.
I write what I learn on the floor at **[rootshift](https://blog.rootshift.dev)** (Korean).

- 🛠 Day to day: Linux · AIX · Windows servers, Cisco/Juniper, VMware, Oracle · Db2 · PostgreSQL · MSSQL · Informix · Elasticsearch
- 🌱 Contributing upstream to the tools I use at work: Ansible PostgreSQL collection, IBM Db2 drivers
- 📈 Building a rule-based crypto grid bot with walk-forward backtesting (Python, stdlib only)
- 🏅 Rolled out an IPSec policy change across 250 servers, solo

<br>

#### 🔨 In progress

| Project | What it is | Status |
|---|---|---|
| **grid-bot** | Upbit KRW spot grid bot. Deterministic risk engine, conservative fill model, walk-forward validation across BTC/ETH (no LLM in the trading loop) | v0.4.1 · backtest → shadow |
| [community.postgresql#1088](https://github.com/ansible-collections/community.postgresql/pull/1088) | `postgresql_privs`: accept a list of schemas, with integration tests | PR open |
| [python-ibmdb#1098](https://github.com/ibmdb/python-ibmdb/pull/1098) | Restore autocommit in `Cursor.executemany` when the batch fails | PR open |
| [perl_DBD-DB2#22](https://github.com/ibmdb/perl_DBD-DB2/pull/22) | Declare DBI as a configure/runtime prerequisite | PR open |
| [rootshift](https://blog.rootshift.dev) | Tech blog: infra troubleshooting, K8s/ELK, side projects | Live |

#### 📝 Recent writing

<!-- BLOG-POST-LIST:START -->
- [LLM 트레이딩봇이 -19.5%를 낸 뒤, 판단을 빼고 규칙만 남긴 그리드봇을 만들었다](https://blog.rootshift.dev/posts/grid-bot-from-llm-losses/)
<!-- BLOG-POST-LIST:END -->

<br>

#### Stack

**Production** ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![AIX](https://img.shields.io/badge/AIX-052FAD?style=flat-square&logo=ibm&logoColor=white) ![Windows Server](https://img.shields.io/badge/Windows_Server-0078D6?style=flat-square&logo=windows&logoColor=white) ![VMware](https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white) ![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=flat-square&logo=cisco&logoColor=white) ![Juniper](https://img.shields.io/badge/Juniper-84B135?style=flat-square&logo=junipernetworks&logoColor=white)

**Databases** ![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white) ![Db2](https://img.shields.io/badge/Db2-052FAD?style=flat-square&logo=ibm&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MSSQL](https://img.shields.io/badge/MSSQL-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)

**Automation & cloud native** ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)

**Code** ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black)

#### Contact

[![Blog](https://img.shields.io/badge/Blog-rootshift-4CAF50?style=flat-square&logo=jekyll&logoColor=white)](https://blog.rootshift.dev)
[![Email](https://img.shields.io/badge/Email-miles@rootshift.dev-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:miles@rootshift.dev)

<!--
Optional: auto-update "Recent writing" from the blog feed.
Add .github/workflows/blog-posts.yml to jongvvon/jongvvon:

name: Latest blog posts
on:
  schedule: [{ cron: "0 0 * * *" }]
  workflow_dispatch:
permissions:
  contents: write
jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: gautamkrishnar/blog-post-workflow@v1
        with:
          feed_list: "https://blog.rootshift.dev/feed.xml"
          max_post_count: 5
-->
