# JBossAS Setup for DataBroker and WebPortal

_Notes only not finished_

Need JBossAS-7.1.1

Create the file (and required directories) `modules/org/postgresql/main/module.xml` within content:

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

Get and copy `postgresql-9.2-1003.jdbc4.jar` to ...

Create 'Management User'

    bin/add-user.sh

Add to a 'standalone/configuration/standalone-full.xml':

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
                        <user-name>ncc</user-name>
                        <password>nccp</password>
                    </security>
                    <validation>
                        <validate-on-match>false</validate-on-match>
                        <background-validation>false</background-validation>
                    </validation>
                    <statement>
                        <share-prepared-statements>false</share-prepared-statements>
                    </statement>
                </xa-datasource>

                    <driver name="postgresql" module="org.postgresql">
                        <xa-datasource-class>org.postgresql.xa.PGXADataSource</xa-datasource-class>
                    </driver>

            <virtual-server name="default-host" enable-welcome-root="false">

Run JBossAS:

    bin/standalone.sh -c standalone-full.xml