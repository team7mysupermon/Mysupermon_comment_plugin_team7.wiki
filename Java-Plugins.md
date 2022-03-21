### Setup of Maven on Windows:

1. Go to website
2. [https://maven.apache.org/](https://maven.apache.org/) 
3. Go to downloads
4. Download the binary zip archive
5. Extract bin folder
6. Add a path to the bin folder inside the maven folder
7. Check with command 
    
    ```kotlin
    mvn --version
    ```

### Setup of Maven and Apache Maven on Ubuntu:

- Maven
    
    In the terminal in home directory run the commands:
    
    ```bash
    sudo apt update
    sudo apt install maven
    mvn -version
    ```
    
- Apache Maven
    
    In the terminal in home directory run the individual commands:
    
    ```bash
    cd /tmp
    wget https://dlcdn.apache.org/maven/maven-3/3.8.4/binaries/apache-maven-3.8.4-bin.tar.gz
    tar -xvzf apache-maven-3.8.4-bin.tar.gz
    cp -r apache-maven-3.8.4 /opt/maven
    sudo nano /etc/profile.d/maven.sh
    ```
    
    In the maven shell file insert the following:
    
    - export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
    - export M2_HOME=/opt/maven
    - export MAVEN_HOME=/opt/maven
    - export PATH=${M2_HOME}/bin:${PATH}
    
    Run the commands:
    
    ```bash
    sudo chmod +x /etc/profile.d/maven.sh
    source /etc/profile.d/maven.sh
    mvn -version
    ```
### Setup of Maven and Apache Maven on macOS

- Using SDKMAN!
    
    ```bash
    sdk install maven
    
    # verify version:
    mvn -version
    ```
    
- Using Homebrew
    
    ```bash
    brew install maven
    
    # verify version:
    mvn -version
    ```
    
- Manually installing Maven
    1. Go to [https://maven.apache.org/download.cgi#downloading-apache-maven-3-8-5](https://maven.apache.org/download.cgi#downloading-apache-maven-3-8-5). 
    2. Select and download a file by own preference e.g. `apache-maven-3.8.5-bin.tar.gz`.
    3. Extract the file to the current user’s home directory
        
        ```bash
        > pwd 
        
        # In this example, the ${username} is mkyong
        /Users/${username}/Downloads
        
        > tar -xvzf apache-maven-3.6.3-bin.tar.gz -C ~
        ```
        
        The Maven folder gets located at `/Users/${username}/apache-maven-3.6.3`
        
    4. Now the environment variables have to be set for `MAVEN_HOME` and updated for `PATH`.
        1. For `zsh` open the profile via
            
            ```bash
            > nano .zshrc
            ```
            
        2. Append the following to the zsh-profile
            
            ```bash
            export MAVEN_HOME=~/apache-maven-3.6.3
            export PATH=$PATH:$MAVEN_HOME/bin
            ```
            
        3. Source to save the changes
            
            ```bash
            source .zshrc
            ```
            
    5. Verify correct installation with `mvn -version`.

### About Maven plugins and initializing the project

The naming convention for Core Maven Plugins is “maven-<taskname>-plugin.

<aside>
💡 DON'T DO THIS! This is an infringement of the Maven Apache Trademark

</aside>

For our projects the plugins should be: <taskname>-maven-plugin.

Click “New project”, and select Maven. Check the “Create from archetype” box.

The archetype we use is the one shown in the window:

   ![Archetype used](https://github.com/team7mysupermon/Mysupermon_comment_plugin_team7/blob/main/wiki_images/java_plugins/java_plugin_1.png)

Click next and name the project “example-maven-plugin”. Fill out the following archetype settings. Some may automatically be initialized. Then click next.

   ![Setting name and archetype settings](https://github.com/team7mysupermon/Mysupermon_comment_plugin_team7/blob/main/wiki_images/java_plugins/java_plugin_2.png)

Finally, you should be taken to the last page:

    ![Finish up settings](https://github.com/team7mysupermon/Mysupermon_comment_plugin_team7/blob/main/wiki_images/java_plugins/java_plugin_3.png)

It should be looking a lot like this. MAVEN NEEDS TO BE INSTALLED HERE!

Click Finish. Maven automatically installs all needed dependencies, and programming can begin.

### pom.xml

> In the project *pom.xml*  file, you can find the provided project metadata and project packaging type as *maven-plugin.* This indicates that this maven project is a maven-plugin and needs to be built as a plugin instead of other commonly used packaging types — *jar* or *war*. Also, a dependency named *maven-plugin-api* is added to provide the necessary APIs to develop the custom plugin.
> 

The pom.xml file by default looks like this:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.team7.devaten</groupId>
  <artifactId>example-maven-plugin</artifactId>
  <packaging>maven-plugin</packaging>
  <version>1.0-SNAPSHOT</version>

  <name>example-maven-plugin Maven Mojo</name>
  <url>https://maven.apache.org</url>

  <dependencies>
    <dependency>
      <groupId>org.apache.maven</groupId>
      <artifactId>maven-plugin-api</artifactId>
      <version>2.0</version>
    </dependency>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>3.8.1</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```

### Notes from a site that is prob wrong

[https://javaranch.com/journal/200607/Plugins.html](https://javaranch.com/journal/200607/Plugins.html)

## What is needed

In general you need 4 things:

1. Define an API, i.e a Java interface for the plugin to implement
2. Determine how the host application gets to know which plugins are available and where to find them
3. Write a ClassLoader that loads the plugin classes
    1. Helps to look into the plugins directory to find additional classes
4. Write a SecurityManager that governs what plugins are allowed to do
    1. Helps to contain the plugin in a sandbox, so a plugin does not have access to everything

### The API

For the host application to treat all plugins the same way, you define an interface that the plugins need to implement

   ![Defining API methods](https://github.com/team7mysupermon/Mysupermon_comment_plugin_team7/blob/main/wiki_images/java_plugins/java_plugin_4.png)

### The plugin acquistion

How does the application get to know about the plugin?

Could be loaded from a particular directory

Also good to consider when the application should scan the directory and discover the plugin

### ClassLoader

The class must extend

```java
java.lang.ClassLoader
```

Has 1 method to implement

- This method takes a string of the name of the class to load and returns and a Class object of that class

All the juicy moistness happens in the loadClass method:

Three cases needs to be considered

1. The class is loaded already, in which it can be found in the cache of loaded classes
2. The class that needs to be loaded is a system class, in which case the loading is delegated to the system ClassLoader
3. If neither of the above, then the plugin directory is examined if it contains a class file with the required name. 
    1. If it does, then the bytes that physically make up the class are loaded and handed off to the defineClass method, which the java.lang.ClassLoader implements

This method only deals with class files, not jar or zip

Can be added with more elaborate file I/O and has little to do with class loading per se

### SecurityManager

needs to extend

```java
java.lang.SecurityManager
```

Only needs to override the methods that specify what permissions to grant or deny

Methods named checkXYZ checks whether access to some specific system feature should be allowed or denied

Each calls the trusted method, which checks whether the executing code runs inside a class loader

- If it is, meaning the code currently running is plugin code, an exception is thrown
    
    ![UML diagrams of initialization of plugin, and the runPlugin method](https://github.com/team7mysupermon/Mysupermon_comment_plugin_team7/blob/main/wiki_images/java_plugins/java_plugin_5.png)
    

## What is Maven?

[https://www.youtube.com/watch?v=JhSBS2OpGdU&ab_channel=ProgrammingTechie](https://www.youtube.com/watch?v=JhSBS2OpGdU&ab_channel=ProgrammingTechie)