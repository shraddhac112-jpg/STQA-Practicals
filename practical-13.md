
public class HelloWorld {

    public static void main(String[] args) {

        System.out.println("Welcome to Jenkins CI Pipeline");

        System.out.println("Java Project Built Successfully");

    }
}

echo Starting Java Build...

javac HelloWorld.java

if %ERRORLEVEL% NEQ 0 exit /b 1

echo Running Java Application...

java HelloWorld

echo Build Completed Successfully

##RESULT 
Started by user

Building in workspace
[Java_CI_Project]

Starting Java Build...

Running Java Application...

Welcome to Jenkins CI Pipeline
Java Project Built Successfully

Build Completed Successfully

Finished: SUCCESS
