# Technologies and tools used
_part 2 of the revision_

Specify in detail all the technologies and tools that were used during the creation of the documentation and the application. Briefly describe them, and state their meaning and place of application. For each listed tool and technology, it is necessary to provide an Internet link where they can be downloaded or learn more about them.

# Examination of the software solution
_part 2 of the revision_

In this chapter, it is necessary to describe the implementation of tests of the implemented functionalities at the level of components and at the level of the entire system with a display of selected test cases. Students should examine the basic functionality and boundary conditions.

## Testing of components
It is necessary to perform unit testing on the classes that implement the basic functionalities. Develop a minimum of 6 test cases in which regular cases, boundary conditions and error throwing will be tested. It is also desirable to create a test case that uses functionalities that are not implemented. It is necessary to attach the source code of all test cases and a presentation of the results of the test in the development environment (pass/fail the test).

## System testing
It is necessary to perform and describe system testing using the Selenium1 framework. Develop a minimum of 4 test cases in which regular cases, boundary conditions and the call to functionality that is not implemented/causes an error will be tested in order to see how the system reacts when something is not fully realized. A test case should consist of an input (eg username and password), an expected output or result, a test step and the obtained output or result. Creating test cases using the Selenium framework can be done using one of the following two tools:
- plugin for Selenium IDE browser - recording user actions for automatic exam repetition
- Selenium WebDriver - support for writing exams in Java, C#, PHP languages ​​using a special programming interface. Details on using the Selenium tool will be presented in a separate lecture during the semester.

# Layout diagram
_part 2 of the revision_
It is necessary to insert the specification layout diagram and describe it. It is possible to insert an instance deployment diagram instead of a specification deployment diagram, provided that the diagram better describes some important part of the system.

# Commissioning instructions
_part 2 of the revision_

In this chapter, it is necessary to provide instructions for putting into operation (eng. deployment) the completed application. For example, for web applications, describe the process that goes from source code to a fully deployed database and server that responds to user queries. For a mobile application, the procedure by which the application is built and placed on one of the stores. For a desktop application, the process by which the application is installed on the computer. If mobile and desktop applications communicate with the server and/or database, describe the procedure for setting them up. When creating the instructions, it is recommended to emphasize the installation steps by using bullet points and to use as many screenshots as possible so that the instructions are clear and easy to follow. The finished application needs to be run on a publicly available server. Students are recommended to use one of the following free services: Amazon AWS, Microsoft Azure or Heroku. Mobile applications should be published on F-Droid, Google Play or Amazon App store.