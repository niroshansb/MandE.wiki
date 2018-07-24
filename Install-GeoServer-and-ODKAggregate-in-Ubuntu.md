In order to run GeoServer and ODKAggregate in your Ubuntu server you need to install Apache Tomcat.

Apache Tomcat is a web server and servlet container that is used to serve Java applications. Tomcat is an open source implementation of the Java Servlet and JavaServer Pages technologies, released by the Apache Software Foundation. This tutorial covers the basic installation and some configuration of Tomcat 8 on your Ubuntu 16.04 server.

Tomcat requires Java to be installed on the server so that any Java web application code can be executed. We can satisfy that requirement by installing OpenJDK with apt-get.

If you are first time using apt, you need to refresh your local package index. 

First, update your apt-get package index:

`sudo apt-get update`

Then install the Java Development Kit package with apt-get:

`sudo apt-get install default-jdk`

Ubuntu's default repositories contain Postgres packages, so we can install these easily using the apt packaging system.

We can then install the Postgres package and a -contrib package that adds some additional utilities and functionality:

`sudo apt-get update` <br>
`sudo apt-get install postgresql postgresql-contrib`

Now that our software is installed, we can go over how it works and how it may be different from similar database management systems you may have used.

not finish working on this.....
