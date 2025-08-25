# Getting Started

Follow these steps to set up and run the project:

## Prerequisites

- **Java Development Kit (JDK)**: Version 6 or later.
- **Maven**: Installed on your system.

### Installing Maven

Refer to the following guides to install Maven:

- [Install Maven on Windows](https://www.baeldung.com/install-maven-on-windows-linux-mac#installing-maven-on-windows)
- [Install Maven on Linux](https://www.baeldung.com/install-maven-on-windows-linux-mac#installing-maven-on-linux)
- [Install Maven on Mac OSX](https://www.baeldung.com/install-maven-on-windows-linux-mac#installing-maven-on-mac-os-x)

## Setting Up the Project

1. Clone the repository:
   ```
   git clone https://github.com/defaultusermanan/defaultusermanan-1.git
   cd defaultusermanan-1/java-hello-world-with-maven-master
   ```

2. Create the directory structure:
   ```
   mkdir -p src/main/java/hello
   ```

3. Add the Java classes:

   - `src/main/java/hello/HelloWorld.java`
     ```java
     package hello;
     public class HelloWorld {
         public static void main(String[] args) {
             Greeter greeter = new Greeter();
             System.out.println(greeter.sayHello());
         }
     }
     ```

   - `src/main/java/hello/Greeter.java`
     ```java
     package hello;
     public class Greeter {
         public String sayHello() {
             return "Hello world!";
         }
     }
     ```

4. Add the Maven configuration file (`pom.xml`) at the root of the project:
   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
       <modelVersion>4.0.0</modelVersion>
       <groupId>org.springframework</groupId>
       <artifactId>jb-hello-world-maven</artifactId>
       <packaging>jar</packaging>
       <version>0.1.0</version>

       <build>
           <plugins>
               <plugin>
                   <groupId>org.apache.maven.plugins</groupId>
                   <artifactId>maven-shade-plugin</artifactId>
                   <version>2.1</version>
                   <executions>
                       <execution>
                           <phase>package</phase>
                           <goals>
                               <goal>shade</goal>
                           </goals>
                           <configuration>
                               <transformers>
                                   <transformer
                                       implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                       <mainClass>hello.HelloWorld</mainClass>
                                   </transformer>
                               </transformers>
                           </configuration>
                       </execution>
                   </executions>
               </plugin>
           </plugins>
       </build>
   </project>
   ```

## Building and Running the Project

1. Compile the project:
   ```
   mvn compile
   ```

2. Package the project:
   ```
   mvn package
   ```

3. Run the application:
   ```
   java -cp target/jb-hello-world-maven-0.1.0.jar hello.HelloWorld
   ```

You should see the output:
```
Hello world!
```
