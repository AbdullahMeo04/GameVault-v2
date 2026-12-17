# GameVault · PR2 · El DAO de ressenyes

Nom i cognoms: Abdullah Meo

## Com s'executa

1. Tingues MariaDB en marxa amb la base de dades `gamevault_proves`.
   Si l'has tocat, torna a executar `sql/01_gamevault_proves.sql` i
   `sql/03_procediments_gamevault.sql` (amb DBeaver o amb la consola).
2. Obre el projecte amb IntelliJ (és un projecte Maven).
3. Executa `cat.pratfp.gamevault.ressenyes.ProvaRessenyes`.

## GAP 10 · Questions (answer each in 2-4 lines)

**1. Connectors (CA 2.1).** Give one advantage and one drawback of
using a JDBC connector such as MariaDB's.

> Answer:
The JDBC connector lets a Java program connect to MariaDB and run SQL queries.
One drawback is that the connector must be added and configured; if the connection fails, the application cannot access the data.

**2. Embedded or independent (CA 2.2).** MariaDB is an independent
database server and SQLite is embedded. What is the difference? What
would you use each one for in GameVault?

> Answer:
MariaDB runs as a separate server that multiple applications can connect to. SQLite is built into the application and stores data in a file.
I would use MariaDB in GameVault to share data between users, and SQLite for local tests or an app that does not need a server.

**3. Table structure (CA 2.5).** Look at the `CREATE TABLE ressenya`
statement in `sql/01_gamevault_proves.sql`. Which constraint prevents
a player from writing two reviews for the same game? Which one makes
the "bad" review in section C fail?

> Answer:
The `UNIQUE (joc_id, jugador_id)` constraint prevents a player from reviewing the same game twice.
The bad review fails because of the `fk_res_jugador` foreign key: player 99 does not exist.

## AI use declaration

If you used any AI tools, say which ones and what you used them for.

> Answer:
I used ChatGPT to translate and understand the questions, get help with Java/JDBC, and draft these README responses.

