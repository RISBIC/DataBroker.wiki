# Setup for JMS Transport

To `standalone-full.xml` add:

```xml
                     <jms-topic name="risbic">
                         <entry name="java:/jboss/exported/jms/topic/risbic"/>
                     </jms-topic>
```