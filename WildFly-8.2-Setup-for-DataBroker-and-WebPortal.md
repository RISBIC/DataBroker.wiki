# DataBroker + WebPortal on WildFly 8.2

Use this guide to setup the DataBroker and WebPortal on WildFly 8.2.

## Prerequisite
Before continuing, please follow the guide below to set up Postgres database:

* [PostgreSQL Setup for DataBroker and WebPortal](PostgreSQL Setup for DataBroker and WebPortal)

## Steps

1. Download WildFly, Unzip (Skip this step if you already have WildFly installed)
  ```bash
  cd /opt/
  wget http://download.jboss.org/wildfly/8.2.0.Final/wildfly-8.2.0.Final.zip
  unzip wildfly-8.2.0.Final.zip
  rm -f wildfly-8.2.0.Final.zip
  ```

2. Setup JBoss Home
  
  N.B. If you skipped 1. Change this to the directory of your WildFly installation.
  ```bash
  export JBOSS_HOME=/opt/wildfly-8.2.0.Final
  ```

3. Setup Postgresql Data Source
  ```bash
  mkdir -p $JBOSS_HOME/modules/system/layers/base/org/postgresql/main
  cd $JBOSS_HOME/modules/org/postgresql/main
  wget http://jdbc.postgresql.org/download/postgresql-9.3-1101.jdbc3.jar
  ```

4. Create module.xml for postgres resource.

  ```bash
  cat > $JBOSS_HOME/modules/system/layers/base/org/postgresql/main/module.xml <<'_EOF' 
  <?xml version="1.0" encoding="UTF-8"?>
  <module xmlns="urn:jboss:module:1.0" name="org.postgresql">
      <resources>
          <resource-root path="postgresql-9.3-1101.jdbc3.jar"/>
      </resources>
      <dependencies><module name="javax.api"/></dependencies>
  </module>
  _EOF
  ```

5. Add the following datasources and driver to the standalone config file:   

  Add the XML Content Below to datasources and drivers section of the standalone xml file:
  ```bash
  $JBOSS_HOME/standalone/configuration/standalone.xml
  ```

  N.B. Be sure to change the username and password to your postgres username and password.

  N.B. Indentation has been left in the XML below so you are able to copy and paste.

  ```xml
                <datasource jndi-name="java:jboss/datasources/PostgreSQLDS" pool-name="PostgresDS">
                    <connection-url>jdbc:postgresql://localhost:5432/databroker</connection-url>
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

6. Create a realm `DataBrokerWebPortalRealm` by adding to standalone xml file `$JBOSS_HOME/standalone/configuration/standalone.xml` the following sections:

   ``` xml
   <security-domain name="DataBrokerWebPortalRealm" cache-type="default">
       <authentication>
           <login-module code="org.jboss.security.auth.spi.DatabaseServerLoginModule" flag="required">
               <module-option name="dsJndiName" value="java:jboss/datasources/PostgreSQLDS"/>
               <module-option name="principalsQuery" value="SELECT password FROM DBWP_Users WHERE username = ?"/>
               <module-option name="rolesQuery" value="SELECT rolename, rolegroup FROM DBWP_Roles WHERE username = ?"/>
               <module-option name="hashAlgorithm" value="SHA-512"/>
               <module-option name="hashEncoding" value="hex"/>
               <module-option name="unauthenticatedIdentity" value="guest"/>
           </login-module>
       </authentication>
   </security-domain>
   ```