<p align="center"><img src="https://raw.githubusercontent.com/diwan-dev/.github/main/profile/diwan.svg" alt="Diwan logo" width="120"></p>

<h1 align="center">Diwan</h1>
<h3 align="center">One office for your app's work: register, track, verify.</h3>

### 📜 The name

**Diwan** (ديوان) is an old name for a register, and for the office that kept it. Every operation
was written into the diwan: what it was, when it was registered, its status and where it was now.
An operation that was not in the diwan did not exist.

Diwan libraries play that role in your app. Database work, settings, validation, collections and shared
contracts go through Diwan, and each operation is logged, checked and has a status.

### 🏛️ An Aristonis project

Diwan is a project of [Aristonis](https://github.com/aristonis) ([aristonis.org](https://aristonis.org)).
It has its own organization only to keep all related Diwan projects in one place.

### 📦 Packages

| Package | What it is | Status |
|---|---|---|
| [diwan-contracts](https://github.com/diwan-dev/diwan-contracts) | Shared interfaces the Diwan libraries implement and accept. | [![Maven Central](https://img.shields.io/maven-central/v/org.aristonis/diwan-contracts?label=Maven%20Central)](https://central.sonatype.com/artifact/org.aristonis/diwan-contracts) |
| [diwan-collections](https://github.com/diwan-dev/diwan-collections) | Read-only sequences that turn into plain JDK collections. | [![Maven Central](https://img.shields.io/maven-central/v/org.aristonis/diwan-collections?label=Maven%20Central)](https://central.sonatype.com/artifact/org.aristonis/diwan-collections) |
| [diwan-database](https://github.com/diwan-dev/diwan-database) | Database layer for Java: connections, nested transactions, schema and query builders, migrations, models with relations. SQLite, PostgreSQL, Android. | [![Maven Central](https://img.shields.io/maven-central/v/org.aristonis/diwan-database?label=Maven%20Central)](https://central.sonatype.com/artifact/org.aristonis/diwan-database) |
| [diwan-config](https://github.com/diwan-dev/diwan-config) | Config sources that every Diwan package reads its settings through. | in progress |
| [diwan-validation](https://github.com/diwan-dev/diwan-validation) | Input validation with typed rules and structured errors. | in progress |
| diwan-console | Commands for Java apps: arguments, options and output. | planned |

All Java packages are published under the groupId `org.aristonis`. Java 17+, no runtime dependency outside Diwan.

### 🔗 Links

- 📖 Docs: [Diwan Database](https://aristonis.org/open-source/diwan-database/docs/main/home) · source in [diwan-docs](https://github.com/diwan-dev/diwan-docs)
- 🐞 Bugs and ideas: open an issue in the package's repository
