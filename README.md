<p align="center"><a href="https://docs.stratumcc.com/"><b>📖 Official documentation</b></a> &nbsp;·&nbsp; <a href="https://stratumcc.com/developers-guide/"><b>🧑‍💻 Developer guides</b></a> &nbsp;·&nbsp; <a href="https://stratumcc.com/"><b>🌐 stratumcc.com</b></a> &nbsp;·&nbsp; <a href="https://download.stratumcc.com/stratum/"><b>⬇️ Download</b></a></p>

<p align="center"><a href="https://stratumcc.com/"><img src="images/stratum-cc.jpg" alt="Stratum CC: self-hosted database orchestration" width="100%"></a></p>

<h2 align="center">Your database clusters, orchestrated. On servers you own.</h2>

<p align="center"><a href="https://stratumcc.com/resources/#releases"><img src="https://img.shields.io/badge/release-1.9.240-6d4aff?style=for-the-badge" alt="Latest release"></a> <a href="https://docs.stratumcc.com/"><img src="https://img.shields.io/badge/docs-docs.stratumcc.com-2dd4bf?style=for-the-badge" alt="Documentation"></a> <a href="https://stratumcc.com/"><img src="https://img.shields.io/badge/web-stratumcc.com-1e1b4b?style=for-the-badge" alt="Website"></a> <a href="https://demo.stratumcc.com/"><img src="https://img.shields.io/badge/live%20demo-open-f59e0b?style=for-the-badge" alt="Live demo"></a></p>

<p align="center"><img src="images/db-postgres.svg" height="44" alt="PostgreSQL" title="PostgreSQL"> &nbsp; <img src="images/db-percona.svg" height="44" alt="Percona XtraDB Cluster" title="Percona XtraDB Cluster"> &nbsp; <img src="images/db-mariadb.svg" height="44" alt="MariaDB Galera" title="MariaDB Galera"> &nbsp; <img src="images/db-mongodb.svg" height="44" alt="MongoDB" title="MongoDB"> &nbsp; <img src="images/db-redis.svg" height="44" alt="Redis and Valkey" title="Redis and Valkey"> &nbsp; <img src="images/db-mssql.svg" height="44" alt="Microsoft SQL Server" title="Microsoft SQL Server"></p>
<p align="center"><sub>PostgreSQL · Percona XtraDB Cluster · MariaDB Galera · MongoDB · Redis · Valkey · Microsoft SQL Server</sub></p>

<table align="center">
<tr>
<td align="center" width="50%" valign="top">
<a href="https://github.com/stratumcc/stratum-cc"><img src="https://img.shields.io/badge/📘%20stratum--cc-product%20and%20docs-6d4aff?style=for-the-badge" alt="stratum-cc repository"></a>
<br><sub>Docs, install guide and 12 PDF guides</sub>
</td>
<td align="center" width="50%" valign="top">
<a href="https://github.com/stratumcc/developer-guides"><img src="https://img.shields.io/badge/🧑‍💻%20developer--guides-tested%20code-2dd4bf?style=for-the-badge" alt="developer-guides repository"></a>
<br><sub>Tested code, 9 languages, 5 databases</sub>
</td>
</tr>
</table>

## What is Stratum CC?

**Stratum CC** is self-hosted software that deploys, monitors, backs up, fails over and live-migrates database clusters on your own servers, in your own data centre or private cloud. It is one signed Linux program with a web console. It is **agentless**: it reaches the database servers over SSH and installs nothing else on them. It installs in about a minute, online or fully offline, and **no data leaves your network**.

One console replaces the separate tools and scripts each database engine usually needs, with the same safety checks for all of them.

> **Never lose the data: it is the main principle of Stratum CC.** Failover happens only when it cannot lose a confirmed write, backups are verified after they are written, and data directories are moved aside, never deleted, before a rebuild or restore.

<p align="center"><img src="images/dashboard.webp" alt="The Stratum CC dashboard: every cluster, its nodes and open alarms on one page" width="92%"></p>

## Production ready, tested, verifiable

Stratum CC is **production ready**. Every failover, live migration and DR drill is tested on real servers for every supported engine, with an application writing the whole time and every confirmed write checked afterwards on every node: **0 of 426,164** confirmed writes lost in 32 failover scenarios on six engines, **0 of 3,067,439** in a full data-centre drill. Every release is signed (Ed25519), lists its SHA-256 checksums and is checked for known vulnerabilities before it is published.

How it is tested, how to verify a release, what it does on your servers and a safe path to production: **[Trust and testing](https://stratumcc.com/trust/)** · [Release test report](https://stratumcc.com/test-results/)

## What it does

<table>
<tr>
<td width="50%" valign="top">

**🚀 Deploy or import**<br>New clusters from the vendor's own packages, or existing clusters brought under management, after checks that stop before anything changes.

**🩺 Monitor and alert**<br>Every node, replication lag, disk and certificate, with alarms by e-mail, Teams, Slack, Telegram and webhooks.

**🔁 Safe automatic failover**<br>The member that holds every confirmed write is promoted; the old writer is fenced first.

**🌐 One HA address**<br>Two proxies share one virtual IP that always leads to the node that takes writes.

</td>
<td width="50%" valign="top">

**💾 Verified backups**<br>Encrypted, checked after they are written, on local, SSH or S3-compatible storage, with point-in-time restore.

**🚚 Live migration**<br>Move an existing database into a highly available cluster while applications keep writing.

**🏢 Disaster recovery**<br>A read-only DR site in a second data centre for every engine, and a standby controller.

**🔐 Security and audit**<br>Verified TLS with a CA per cluster, two-factor sign-in, a signed activity log and a query log.

</td>
</tr>
</table>

## How it works

### Without an HA address (no HAProxy, no virtual IP)

<p align="center"><img src="images/no-ha-address.svg" alt="Animation: applications connect straight to the primary node; it stops and a new primary is promoted, but every application still points at the stopped node and has to be changed by hand" width="100%"></p>
<p align="center"><sub>The usual problem: applications are set up with the primary's own address. The replicas copy every change, and when the primary stops the cluster can promote one of them, but every application still points at the old primary until someone changes it.</sub></p>

### One HA address

<p align="center"><img src="images/ha-virtual-ip.svg" alt="Animation: applications connect to one virtual IP held by proxy 1, which sends them to the node that takes writes; proxy 1 stops, proxy 2 takes the same address within seconds and applications keep connecting; proxy 1 comes back as the standby" width="100%"></p>
<p align="center"><sub>Two proxies share one virtual IP. The proxy that holds it sends every connection to the node that takes writes. If it stops, the other proxy takes the same address within seconds, so applications never change their connection settings. <a href="https://docs.stratumcc.com/ha-endpoint">HA address guide</a></sub></p>

### Automatic failover inside a cluster

<p align="center"><img src="images/cluster-failover.svg" alt="Animation: applications write through one virtual IP to node 1; node 1 goes offline; the Stratum CC controller checks every member, fences node 1 and promotes node 2; traffic follows to node 2 and node 1 rejoins as a replica; 0 confirmed writes lost" width="100%"></p>
<p align="center"><sub>A failover as Stratum CC runs it: the safe replica is promoted, the old primary is fenced first, and no confirmed write is lost.</sub></p>

### Disaster recovery between two data centres

<p align="center"><img src="images/dr-failover.svg" alt="Animation: a main data centre and a DR data centre, each with a three-node cluster; the main site is lost, the standby controller promotes the DR site and applications follow the DNS name there" width="100%"></p>
<p align="center"><sub>A read-only DR site follows the main cluster over TLS. If the main data centre is lost, the standby controller promotes the DR site; a planned switchover loses nothing. <a href="https://stratumcc.com/disaster-recovery/">How DR works</a></sub></p>

### A witness in a third site

<p align="center"><img src="images/dr-witness.svg" alt="Animation: a witness at 203.0.113.50 in a third site checks the database port of every server of the main site (192.0.2.11 to .13) and the DR site (198.51.100.11 to .13); the main site is cut off; after 60 seconds the witness and the controller agree, a critical alarm appears, a person clicks Fail over (witness confirms), the epoch goes up at the witness first, the DR site is promoted and db.example.com moves to 198.51.100.20" width="100%"></p>
<p align="center"><b>Two data centres provide redundancy. A third witness provides independent confirmation. Together, they add another layer of confidence to disaster recovery failover.</b></p>
<p align="center"><sub>A small witness (the same signed program, run as <code>stratum witness</code>) watches both sites from a third place and holds each DR pair's epoch. When it and the controller both lose the main site, the failover becomes one click. Nothing moves by itself. Example addresses. <a href="https://stratumcc.com/assets/docs/stratum-cc-dr-witness-guide.pdf">DR Witness Guide (PDF)</a></sub></p>

1. **The controller** is one Linux server with the web console. It keeps secrets encrypted and runs every task as a job with a full log.
2. **The database servers** run only the database. The controller reaches them over SSH and checks each step before the next one.
3. **Applications** connect to one virtual IP. After a failover the same address leads to the new writer within seconds.
4. **If the controller stops, the databases keep working.** It picks up where it was when it comes back.

## Repositories

<table>
<tr>
<td width="50%" valign="top">

### 📘 [stratum-cc](https://github.com/stratumcc/stratum-cc)
The product: what Stratum CC does, how it works, the install guide, the changelog and twelve PDF guides (user guide, failover, disaster recovery, DR witness, AWS, self-hosted, test report).

</td>
<td width="50%" valign="top">

### 🧑‍💻 [developer-guides](https://github.com/stratumcc/developer-guides)
Tested sample code for **9 languages** and **5 databases**: verified TLS with the cluster CA, the HA endpoint, and retries that never write a transaction twice.

</td>
</tr>
</table>

## Get started

```bash
wget https://download.stratumcc.com/stratum/install-stratum.sh https://download.stratumcc.com/stratum/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS      # must print: install-stratum.sh: OK
sudo bash install-stratum.sh
```

Then open `https://SERVER-IP:9443` and create the first administrator. Full guide: [install Stratum CC](https://github.com/stratumcc/stratum-cc/blob/main/docs/install.md).

| Edition | |
| --- | --- |
| **Free** | One cluster of up to three nodes, no time limit, every update |
| **30-day test** | Every function, then back to the free edition without deleting anything |
| **Subscription** | More clusters and nodes, on request |

<p align="center">
<a href="https://stratumcc.com/"><b>Website</b></a> · <a href="https://docs.stratumcc.com/"><b>Documentation</b></a> · <a href="https://stratumcc.com/video-guide/"><b>Video guides</b></a> · <a href="https://stratumcc.com/test-results/"><b>Test results</b></a> · <a href="https://stratumcc.com/trust/"><b>Trust and testing</b></a> · <a href="https://stratumcc.com/contact/"><b>Contact</b></a>
</p>
