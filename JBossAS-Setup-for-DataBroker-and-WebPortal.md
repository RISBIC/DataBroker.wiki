# JBossAS Setup for DataBroker and WebPortal

_Not tested_

Use this guide to setup the DataBroker and WebPortal on JBossAS-7.1.1

## Prerequisite

Before continuing, please follow the guide below to set up Postgres database:

https://github.com/arjuna-technologies/DataBroker/wiki/PostgreSQL-Setup-for-DataBroker-and-WebPortal

##Steps

1. Create the file (and required directories) `modules/org/postgresql/main/module.xml` with content:

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>

  <module xmlns="urn:jboss:module:1.1" name="org.postgresql">
      <resources>
          <resource-root path="postgresql-9.2-1003.jdbc4.jar"/>
      </resources>
      <dependencies>
          <module name="javax.api"/>
          <module name="javax.transaction.api"/>
          <module name="javax.servlet.api" optional="true"/>
      </dependencies>
  </module>
  ```

2. Get and copy `postgresql-9.2-1003.jdbc4.jar` to `modules/org/postgresql/main`:

  ```bash
  mkdir -p $JBOSS_HOME/modules/org/postgresql/main
  cd $JBOSS_HOME/modules/org/postgresql/main
  wget http://jdbc.postgresql.org/download/postgresql-9.2-1003.jdbc4.jar
  ```

3. Create 'Management User' by running:

  ```bash
  bin/add-user.sh
  ```
4. Create a data source `PostgrSQLDS` by adding to a 'standalone/configuration/standalone-full.xml' the following sections (replacing `your username` and `your password`):

  ```xml
                <xa-datasource jndi-name="java:jboss/datasources/PostgreSQLDS" pool-name="Metadata" use-ccm="false">
                    <xa-datasource-property name="ServerName">
                        localhost
                    </xa-datasource-property>
                    <xa-datasource-property name="PortNumber">
                        5432
                    </xa-datasource-property>
                    <xa-datasource-property name="DatabaseName">
                        metadata
                    </xa-datasource-property>
                    <driver>postgresql</driver>
                    <xa-pool>
                        <is-same-rm-override>false</is-same-rm-override>
                        <interleaving>false</interleaving>
                        <pad-xid>false</pad-xid>
                        <wrap-xa-resource>false</wrap-xa-resource>
                    </xa-pool>
                    <security>
                        <user-name>your username</user-name>
                        <password>your password</password>
                    </security>
                    <validation>
                        <validate-on-match>false</validate-on-match>
                        <background-validation>false</background-validation>
                    </validation>
                    <statement>
                        <share-prepared-statements>false</share-prepared-statements>
                    </statement>
                </xa-datasource>
  ```

  ```xml
                    <driver name="postgresql" module="org.postgresql">
                        <xa-datasource-class>org.postgresql.xa.PGXADataSource</xa-datasource-class>
                    </driver>
  ```

5. Disable welcome root content by changing `true` to `false` in the `virtual-server` line:

  ```xml
           <virtual-server name="default-host" enable-welcome-root="false">
  ```

6. Create a realm `DataBrokerWebPortalRealm` by adding to a 'standalone/configuration/standalone-full.xml' the following sections:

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

7. Run JBossAS:

   ```bash
   bin/standalone.sh -c standalone-full.xml
   ```