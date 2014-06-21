export JBOSS_HOME=<JBoss Dir>

mkdir -p $JBOSS_HOME/modules/org/postgresql/main
cd $JBOSS_HOME/modules/org/postgresql/main
wget http://jdbc.postgresql.org/download/postgresql-9.3-1101.jdbc3.jar

# Create file $JBOSS_HOME/modules/org/postgresql/main/module.xml with the following content

```xml
<?xml version="1.0" encoding="UTF-8"?>
<module xmlns="urn:jboss:module:1.0" name="org.postgresql">
    <resources>
        <resource-root path="postgresql-9.3-1101.jdbc3.jar"/>
        </resources>
    <dependencies><module name="javax.api"/></dependencies>
</module>
```

# Add the following datasource and driver to the datasources and drivers section of the the $JBOSS_HOME/standalone/configuration/standalone.xml file.

# N.B. Be sure to change the username and password to your postgres username and password.

```xml
                <datasource jndi-name="java:jboss/datasources/PostgresDS" pool-name="PostgresDS">
                    <connection-url>jdbc:postgresql://localhost:5432/jboss</connection-url>
                    <driver-class>org.postgresql.Driver</driver-class>
                    <driver>postgresql-jdbc4</driver>
                    <pool>
                        <min-pool-size>2</min-pool-size>
                        <max-pool-size>20</max-pool-size>
                        <prefill>true</prefill>
                    </pool>
                    <security>
                        <user-name>postgres username</user-name>
                        <password>postgres password</password>
                    </security>
                    <validation>
                        <check-valid-connection-sql>SELECT 1</check-valid-connection-sql>
                    </validation>
                </datasource>
```

```xml
                    <driver name="postgresql-jdbc4" module="org.postgresql"/>
```