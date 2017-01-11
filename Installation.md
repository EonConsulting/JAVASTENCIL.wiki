Welcome to the JAVASTENCIL wiki!


# Pre-Requisites

You should install Tsugi PHP and set it up:

   https://github.com/csev/tsugi
   
This sets up all the database tables.

## Using from pom.xml

this artifact is in sonatype, add these entries to your pom.xml as follows:

     <dependency>
         <groupId>org.tsugi</groupId>
         <artifactId>tsugi-java</artifactId>
         <version>0.1-SNAPSHOT</version>
     </dependency>

     <dependency>
         <groupId>org.tsugi</groupId>
         <artifactId>tsugi-util</artifactId>
         <version>0.1-SNAPSHOT</version>
     </dependency>
	 
In order to get the snapshot versions ass this to your pom.xml:

    <repositories>
       <repository>
         <id>ossrh</id>
         <name>Sonatype</name>
         <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
         <layout>default</layout>
         <snapshots>
           <enabled>true</enabled>
         </snapshots>
       </repository>
    </repositories>
	
# Database Setup

This is expecting that PHP Tsugi already is installed running and its database is created and available on localhost:8889 using
the default account, password, and database name and that the tables already exist. If you want to change this, edit the file

    src/main/resources/tsugi.properties

# Finally 

Download Zip From  https://github.com/EonConsulting/JAVASTENCIL

unzip it in your workbench and have fun.