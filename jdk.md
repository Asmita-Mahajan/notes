All three JDK, JRE and JVM are interdependent. JDK is Java Development Kit primarily meant for Developers to develop Java based applications.

JRE is Java Runtime Environment where Java program runs. JDK carries JRE as an integral part of it.
 JRE is an implementation of the JVM.


JDK:
JDK is an abbreviation for Java Development Kit which includes all the tools, executables, and binaries required to compile, debug, and execute a Java Program.
JDK is platform dependent i.e. there are separate installers for Windows, Mac, and Unix systems.
JDK includes both JVM and JRE and is entirely responsible for code execution. It is the version of JDK that represents a version of Java.

JRE:
JRE is a Java Runtime Environment which is the implementation of JVM i.e. the specifications that are defined in JVM are implemented and create a corresponding environment for the execution of code.
 JRE comprises mainly Java binaries and other classes to execute the program like JVM which physically exists. 
 Along with Java binaries JRE also consists of various technologies of deployment, user interfaces to interact with code executed, some base libraries for different functionalities, and language and util-based libraries.


 JVM
JVM is the abbreviation for Java Virtual Machine which is a specification that provides a runtime environment in which Java byte code can be executed
It is JVM which is responsible for converting Byte code to machine-specific code.
It can also run those programs which are written in other languages and compiled to Java bytecode. 
The JVM performs the mentioned tasks: Loads code, Verifies code, Executes code, and Provides runtime environment.

# Differences Between JDK, JRE, and JVM

| Sr. No. | Key                  | JDK                                                                                                                   | JRE                                                                                                                                                                                                 | JVM                                                                                                                                                                                                 |
|---------|----------------------|-----------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1       | Definition           | **JDK (Java Development Kit)** is a software development kit to develop applications in Java. In addition to JRE, JDK also contains development tools (compiler, JavaDoc, Java Debugger, etc.). | **JRE (Java Runtime Environment)** is the implementation of JVM. It is a software package that provides Java class libraries, JVM, and other components to run applications written in Java. | **JVM (Java Virtual Machine)** is an abstract machine that is platform-dependent. It has three notions: specification (requirements), implementation (program meeting requirements), and instance (runtime execution of bytecode). |
| 2       | Prime Functionality  | Primarily used for **development** and code execution.                                                                | Responsible for **creating environment** for code execution.                                                                                                                                        | Specifies implementations and provides them to JRE.                                                                                                                                                  |
| 3       | Platform Independence| Platform dependent — different JDKs are required for different platforms.                                              | Platform dependent — like JDK, different JREs are required for different platforms.                                                                                                                  | Platform independent — JVM specification ensures bytecode runs on any system with a JVM implementation.                                                                                             |
| 4       | Tools                | Contains tools for **developing, debugging, and monitoring** Java applications.                                        | Does not contain development tools like compiler or debugger. Instead, it includes class libraries and supporting files required by JVM to run programs.                                             | Does not include software development tools.                                                                                                                                                         |
| 5       | Implementation       | JDK = JRE + Development tools                                                                                          | JRE = JVM + Libraries to run applications                                                                                                                                                            | JVM = Runtime environment for executing Java bytecode                                                                                                                                                |


##
public − defines the scope of the main method. Being public, this method can be called by external program like JVM.
static − defines the state of the main method. Being static, this method can be called by external program like JVM without first creating the object of the class.
void − defines the return type of the main method. Being void, this method is not returning any value.
main − name of the method
String []args − arguments passed on command line while executing the java command.
