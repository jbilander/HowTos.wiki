### HelloWorld from Java jsp with OpenJDK 11 packaged Maven war and deploy on Tomcat 9

Download latest _OpenJDK 11_ binary distribution from _adoptopenjdk.net_, I will use Windows here:

<a href="images/howto_war/download_openjdk11.jpg">
<img src="images/howto_war/download_openjdk11.jpg" width="423" height="327">
</a>

Unzip to your prefered destination, e.g.

    C:\Program Files\Java

It should now look like this:

    Directory of C:\Program Files\Java\jdk-11.0.1+13
    2018-11-09  16:31    <DIR>          bin
    2018-11-09  16:30    <DIR>          conf
    2018-11-09  16:30    <DIR>          demo
    2018-11-09  16:30    <DIR>          include
    2018-11-09  16:30    <DIR>          jmods
    2018-11-09  16:30    <DIR>          legal
    2018-11-09  16:30    <DIR>          lib
    2018-11-09  16:30             1 230 release

Download, install and start latest _IntelliJ IDEA Community Edition, version 2018.3.3_, at the time of writing.

<a href="images/howto_war/intellij_community_edition_pic1.jpg">
<img src="images/howto_war/intellij_community_edition_pic1.jpg" width="257" height="141">
</a>
<a href="images/howto_war/intellij_community_edition_pic2.jpg">
<img src="images/howto_war/intellij_community_edition_pic2.jpg" width="320" height="200">
</a>

Create a new project, we call it HelloWorld, make sure the JDK 11 is selected as the Project SDK:

<a href="images/howto_war/intellij_community_edition_pic3.jpg">
<img src="images/howto_war/intellij_community_edition_pic3.jpg" width="341" height="250">
</a>
<a href="images/howto_war/intellij_community_edition_pic4.jpg">
<img src="images/howto_war/intellij_community_edition_pic4.jpg" width="288" height="250">
</a>
<p>
<a href="images/howto_war/intellij_community_edition_pic5.jpg">
<img src="images/howto_war/intellij_community_edition_pic5.jpg" width="341" height="296">
</a>
<a href="images/howto_war/intellij_community_edition_pic6.jpg">
<img src="images/howto_war/intellij_community_edition_pic6.jpg" width="341" height="296">
</a>
</p>
    
Right click the project folder and _Add framework support... -> Maven_ 
<p>
<a href="images/howto_war/intellij_community_edition_pic7.jpg">
<img src="images/howto_war/intellij_community_edition_pic7.jpg" width="523" height="248">
</a>
</p>
<p>
<a href="images/howto_war/intellij_community_edition_pic8.jpg">
<img src="images/howto_war/intellij_community_edition_pic8.jpg" width="523" height="248">
</a>
</p>
<p>
<a href="images/howto_war/intellij_community_edition_pic9.jpg">
<img src="images/howto_war/intellij_community_edition_pic9.jpg" width="276" height="215">
</a>
<a href="images/howto_war/intellij_community_edition_pic10.jpg">
<img src="images/howto_war/intellij_community_edition_pic10.jpg" width="453" height="215">
</a>
</p>

This creates a pom.xml file, put these lines in the file:

    <?xml version="1.0" encoding="UTF-8"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
        <modelVersion>4.0.0</modelVersion>

        <groupId>com.example</groupId>
        <artifactId>HelloWorld</artifactId>
        <version>1.0-SNAPSHOT</version>
        <packaging>war</packaging>

        <build>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.8.0</version>
                    <configuration>
                        <release>11</release>
                    </configuration>
                </plugin>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-war-plugin</artifactId>
                    <version>3.2.2</version>
                    <configuration>
                        <warName>hellofromjava##${project.artifactId}</warName>
                        <failOnMissingWebXml>false</failOnMissingWebXml>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    </project>

Click _Import Changes_:

<p>
<a href="images/howto_war/intellij_community_edition_pic11.jpg">
<img src="images/howto_war/intellij_community_edition_pic11.jpg" width="371" height="225">
</a>
</p>

Now create a folder _webapp_ under the folder _src/main_ by right clicking the _main_ folder:

<p>
<a href="images/howto_war/intellij_community_edition_pic12.jpg">
<img src="images/howto_war/intellij_community_edition_pic12.jpg" width="345" height="196">
</a>
<a href="images/howto_war/intellij_community_edition_pic13.jpg">
<img src="images/howto_war/intellij_community_edition_pic13.jpg" width="338" height="115">
</a>
</p>