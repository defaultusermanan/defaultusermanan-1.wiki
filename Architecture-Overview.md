# Architecture Overview

## Project Structure

The project follows a simple directory structure:

```
├── src
│   └── main
│       └── java
│           └── hello
│               ├── HelloWorld.java
│               └── Greeter.java
├── pom.xml
```

### Key Components

1. **HelloWorld.java**
   - Entry point of the application.
   - Creates an instance of `Greeter` and prints the greeting message.

2. **Greeter.java**
   - Contains the logic for generating the greeting message.

3. **pom.xml**
   - Maven configuration file.
   - Defines project metadata, dependencies, and build plugins.

## Build Process

The project uses Maven for building and packaging:

1. **Compile**: Converts source code into bytecode.
2. **Package**: Bundles the compiled code into a JAR file.
3. **Run**: Executes the application using the packaged JAR file.

## Dependencies

The project does not use any external dependencies, making it lightweight and easy to understand.
