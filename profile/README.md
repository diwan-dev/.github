<p align="center"><img src="https://raw.githubusercontent.com/diwan-dev/.github/main/profile/diwan.svg" alt="Diwan logo" width="120"></p>

<h1 align="center">Diwan</h1>
<h3 align="center">One office for your app's work: register, track, verify.</h3>

### 📜 The name

In Arab government and company work, the **Diwan office** (ديوان الصادر والوارد) is where every
operation between departments is registered. A department does not go to another department
directly. It goes to the Diwan, which knows what each operation is, its status, when it was
registered and where it is now. An operation that is not registered in the Diwan does not exist.

Diwan libraries play that role in your app. Database work, collections and shared contracts go
through Diwan, and each operation is logged, checked and has a status.

### 📦 Packages

| Package | What it is | Status |
|---|---|---|
| [diwan-database](https://github.com/diwan-dev/diwan-database) | Database layer for Java: connections, nested transactions, schema and query builders, migrations, models with relations. SQLite, PostgreSQL, Android. | [![Maven Central](https://img.shields.io/maven-central/v/org.aristonis/diwan-database?label=Maven%20Central)](https://central.sonatype.com/artifact/org.aristonis/diwan-database) |
| diwan-collections | Read-only sequences that turn into plain JDK collections. | in progress |
| diwan-contracts | Shared interfaces the Diwan libraries implement and accept. | in progress |

All Java packages are published under the groupId `org.aristonis`. Java 17+, no runtime dependency.

### 🔗 Links

- 📖 Docs: [Diwan Database](https://aristonis.org/open-source/diwan-database/docs/main/home)
- 🏛️ Maintained by [Aristonis](https://github.com/aristonis) · [aristonis.org](https://aristonis.org)
- 🐞 Bugs and ideas: open an issue in the package's repository
