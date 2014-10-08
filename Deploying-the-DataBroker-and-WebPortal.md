# Deploying the DataBroker and WebPortal

## Prerequisite

Before continuing, please follow the guide below to set up Postgres database and set up for WildFly or JBossAS:

* https://github.com/arjuna-technologies/DataBroker/wiki/PostgreSQL-Setup-for-DataBroker-and-WebPortal
* https://github.com/arjuna-technologies/DataBroker/wiki/JBossAS-Setup-for-DataBroker-and-WebPortal
* https://github.com/arjuna-technologies/DataBroker/wiki/WildFly-Setup-for-DataBroker-and-WebPortal

## On Wildfly

Get the DataBroker and WebPortal source:

```bash
git clone https://github.com/arjuna-technologies/DataBroker.git
```

Ensure that the commented out parts of the file `pom.xml`, `control-ws/pom.xml`, `metadata-ws/pom.xml` and `webportal-comms/pom.xml` are appropriate for Wildfly.

Build and deploy the DataBroker and WebPortal:

```bash
mvn -Dwildfly.username="my username" -Dwildfly.password="my password" \
    -Dwildfly.hostname="my hostname" -P wildfly clean install
```
## On JBossAS

Get the DataBroker and WebPortal source:

```bash
git clone https://github.com/arjuna-technologies/DataBroker.git
```

Ensure that the commented out parts of the file `pom.xml`, `control-ws/pom.xml`, `metadata-ws/pom.xml` and `webportal-comms/pom.xml` are appropriate for JBossAS.

Build and deploy the DataBroker and WebPortal:

```bash
mvn -Dwildfly.username="my username" -Dwildfly.password="my password" \
    -Dwildfly.hostname="my hostname" -P jbossas clean install
```