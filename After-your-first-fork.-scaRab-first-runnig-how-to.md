Welcome to the scaRab wiki!

Keep caml! This is not a double click!!!

To run this web app in testing local mode you must follow this points: 
- create e **namedomain** in your hosts file.
- install Tomcat 7.x
- install Maven
- set your server.xml tomcat conf file with **your namedomain** in Host section
- install jdk/jre 1.7 (at this time scaRab is tested fine with this jvm) 
- install Eclipse or other Java j2ee IDE
- create a server with location on your **Tomcat 7.x**
- install Mysql RDBMS
- install Mongo NoSQL DB
- Hook for src: create a new dynamic web project in your IDE. After delete this one, but in pop-up confirm delete folder in workspace you do not check it. And then a) copy the content of your new dynamic web project (ide files) in your local forked repository /Scarab folder b) link this folder in your workspace IDE c) import project linked in previous step.
- update your imported project with Maven to solve dipendencies.
- Come in some source first modified: a) define create your filesystem properties file to connection. b) add its path in WEB-INF/dbContext.xml file at PropertyPlaceholderConfigurer bean.
- In context.xml (Tomcat) set these Environment variables: a) _internalResourceScarabPath_ (the filesystem path for resource file. At now for resource scaRab package there is a half config. You must define the sub-path between your catalina path as until resource package) b) _externalResourceScarabPath_ (value this if you want add custom resources). c) end _sessionCookiePath_  
- create a Mysql new DB
- import the dump file (.sql in root)
- create e Mongo new DB
- Please, keep in mind the /ScarabWeb absolute folder path, with folder name.
- Insert a row in Mysql newdbname.param table value of previous path with _WebContentPath_ like field name. 




   