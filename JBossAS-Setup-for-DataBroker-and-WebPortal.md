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

Connect to JBossAS Management Console at web address `http://localhost:9990` and create a data source `PostgrSQLDS`.

Run JBossAS:

    bin/standalone.sh -c standalone-full.xml