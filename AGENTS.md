# AGENTS.md

## Cursor Cloud specific instructions

Qcadoo MES is a Java 8 / Maven multi-module web app (Spring 3.2 + Hibernate 3.6 +
AspectJ, deployed on Tomcat, backed by PostgreSQL). The repo aggregates ~60 plugin
modules (`mes-plugins/*`) into one WAR (`mes-application`). It depends on the
proprietary **qcadoo framework**, pulled as rolling `1.5-SNAPSHOT` artifacts from
`nexus.qcadoo.org`. Those snapshots move forward independently of this repo, so this
commit needs a few dependency/config adjustments to build and run against the current
snapshots (already committed; see git history for `poi`, `jettison`, `passwordEncoder`,
`hotDeploy`, ESAPI). The environment snapshot already has JDK 8, Maven, PostgreSQL and a
populated `~/.m2` (see "Pre-provisioned" below); the startup update script only refreshes
Maven dependencies (`mvn ... dependency:go-offline`).

### Pre-provisioned in the VM snapshot (do NOT re-do; not in the update script)
- **JDK 8** (Temurin) at `/usr/lib/jvm/temurin-8-jdk-amd64`. Maven is pinned to it via
  `~/.mavenrc` (`export JAVA_HOME=...`). The super-pom enforces Java 1.8 and the
  Spring/Hibernate/AspectJ stack does not run on the system JDK 21 — always build/run
  with JDK 8.
- **`~/.m2/settings.xml`**: mirrors the project's `http://` qcadoo repos to `https://`
  (Maven 3.8+ blocks plain http). Required for dependency resolution.
- **`com.logdigger:logdigger-connector-core:3.0.2` / `:logdigger-connector-jdbc:3.0.2`**:
  this dependency's only host (`maven.logdigger.com`) is dead and the artifact exists on
  no public repo. A minimal source-compatible **stub** is installed in `~/.m2`
  (`~/.m2/repository/com/logdigger/...`) so `mes-plugins-basic` compiles/runs. It only
  backs an optional error-log→JIRA integration that is disabled by default. If `~/.m2`
  ever loses it, recreate two tiny jars providing `com.logdigger.connector.{AttributeProvider,
  ErrorLog,ResultsPage,ErrorLogStore}`, `com.logdigger.connector.servlet.LogDiggerConnectorFilter`
  and `com.logdigger.jdbc.JdbcErrorLogStore`, then `mvn install:install-file` them as the
  two artifacts above.
- **PostgreSQL** with database `mes`, role `postgres`/`postgres123` (matches
  `mes-application/conf/tomcat/db.properties` → `jdbc:postgresql:mes`). Start it with
  `sudo service postgresql start` (not auto-started on boot).

### Build / test
- Build everything: `mvn clean install -DskipTests` (from repo root).
- Run tests: `mvn test`.
- There is no lint step (only an Eclipse formatter config, `formatter.xml`).

### Run the application (development) — non-obvious caveats
1. Package the runnable Tomcat bundle (deps must already be installed):
   `mvn package -Ptomcat -Dprofile=tomcat -pl mes-application -DskipTests`
   → produces `mes-application/target/tomcat-archiver/mes-application/` (a full Tomcat with
   the app as ROOT, config in `qcadoo/`, startup in `bin/`).
2. Start it with **JDK 8 and a country-bearing locale**:
   ```
   export JAVA_HOME=/usr/lib/jvm/temurin-8-jdk-amd64
   export CATALINA_HOME=mes-application/target/tomcat-archiver/mes-application
   export CATALINA_BASE=$CATALINA_HOME
   export CATALINA_OPTS="-Duser.language=en -Duser.country=US"
   "$CATALINA_HOME/bin/catalina.sh" run    # logs under $CATALINA_HOME/logs
   ```
   - **Locale is required**: on a fresh DB the `basic` plugin runs
     `ParameterModelHooks.setDefaultCurrency` → `Currency.getInstance(<default locale>)`;
     the tmux/CI default locale is `C.UTF-8` (no country) and crashes context init with
     `IllegalArgumentException`. Pass `-Duser.country=US` (or run under `LANG=en_US.UTF-8`).
   - The app listens on `http://localhost:8080/` (login at `/login.html`). First startup
     auto-creates the schema (`hibernateHbm2ddlAuto=update`) and seeds default users.
   - Default login: **`superadmin` / `superadmin`** (also `admin`/`admin`).
   - Static UI assets are served from the framework jars because `hotDeploy=false`
     (committed). With `hotDeploy=true` qcadoo reads assets from a non-existent source
     path and every CSS/JS returns HTTP 500.

### Fresh-database setup (only needed when starting from an empty `mes` DB)
The seeded `superadmin` group starts with only `ROLE_SUPERADMIN`, and reference
dictionaries are empty, so the product/order modules are not usable until you seed them.
After the first successful startup, run (psql as `postgres`/`postgres123` on db `mes`):
```sql
-- grant the Super admin group every role (full menu/page access)
INSERT INTO jointable_group_role (group_id, role_id)
SELECT (SELECT id FROM qcadoosecurity_group WHERE name='Super admin'), r.id
FROM qcadoosecurity_role r
WHERE NOT EXISTS (SELECT 1 FROM jointable_group_role gr
                  WHERE gr.group_id=(SELECT id FROM qcadoosecurity_group WHERE name='Super admin')
                    AND gr.role_id=r.id);
-- seed measurement units (products require a default unit)
INSERT INTO qcadoomodel_dictionaryitem (id, name, dictionary_id, priority, active)
SELECT nextval('qcadoomodel_dictionaryitem_id_seq'), u.name,
       (SELECT id FROM qcadoomodel_dictionary WHERE name='units'), u.pri, true
FROM (VALUES ('pc',1),('kg',2),('l',3),('m',4),('h',5)) AS u(name,pri);
```
Then re-login. Note: on a fresh DB the `*dto` grid views (e.g. `basic_productdto`) are
created by Hibernate as empty tables rather than qcadoo views, so list grids may show
"No record found" even after a successful save — the data is still persisted (verify via
the `basic_product` table). Loading `mes-application/src/main/resources/schema/demo_db_en.sql`
into the DB before first start is an alternative that ships richer demo data, but its
`superadmin` group uses a limited license (`02officeLicense`) and stores SHA-256 password
hashes; the committed `passwordEncoder=sha` setting is what lets those hashes authenticate.
