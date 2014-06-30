WebPortal Security Setup (Notes)
================================

``` xml
<security-domain name="DataBrokerWebPortalRealm" cache-type="default">
    <authentication>
        <login-module code="org.jboss.security.auth.spi.DatabaseServerLoginModule" flag="required">
            <module-option name="dsJndiName" value="java:jboss/datasources/PostgreSQLDS"/>
            <module-option name="principalsQuery" value="SELECT password FROM  WHERE DBWP_Prinicipals username = ?"/>
            <module-option name="rolesQuery" value="select rolename, rolegroup from DBWP_Roles where username = ?"/>
        </login-module>
    </authentication>
</security-domain>
```

