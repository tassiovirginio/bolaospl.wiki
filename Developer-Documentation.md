# 1. Introduction

SISBOLÃO is a tool based on the concept of sweepstakes, a mode of betting where the guesser can bet on the outcome of a future event, usually sporting like the goals of a football match or a championship winner.

Whereas there may be several variations between systems for sweepstakes, the proposal is to develop  Software Products Line (SPL), which can be defined as a family of softwares that have features in common and different features, called variants. Apel e Kästner (2009) define feature as:

> a unit of functionality of a software system that satisfies a requirement, represents a design decision, and provides a potential configuration option. The basic idea of FOSD is to decompose a software system in terms of the features it provides. The goal of the decomposition is to construct well-structured software that can be tailored to the needs of the user and the application scenario. Typically, from a set of features, many different software systems can be generated that share common features and differ in other features. The set of software systems generated from a set of features is also called a software product line.

This documentation consists of a support artifact to assist developers in the process of configuring the development environment, as well as the generation and execution of SISBOLÃO's SPL products. For a better understanding of the tool, it is also indicated the reading of the Project Documentation artifact and the User Manual.

# 2. Prerequisites

The development team should present skills with Feature Model, Antenna, Java Enterprise Edition (Java EE) development skills, HTML5, CSS3, Bootstrap, Wicket, conditional compilation and code versioning with Git and be receptive to learning new technologies.

Taking into account that the system will be developed for the WEB platform and in the Java language, the machine must present Java, specifically the [JDK 8](https://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html) or the latest version of it. For system compilation and server startup, the Gradle 5 tool was used. [On Gradle](https://gradle.org/install/), official website, it has a detailed installation tutorial for Linux and Windows environments.

# 3. Project code

For code versioning and teamwork, GitHub, a source code hosting platform with version control using Git, was used. To clone the GitHub project, open the terminal and enter the following command:

`$ git clone https://github.com/tassiovirginio/bolaospl`
	
After cloning the project, open Eclipse to import the project and configure the source by accessing:
     1. `Properties`
     2. `Java Build Path`
     3. `Source add`: src/bolao/src/main/java

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/01.png?raw=true)
**Figure 1:** Source configuration

# 4. Running the system

With the environment set up and the project cloned, we can test if the application is running normally. Open the project folder from the terminal where the project was cloned and run the `cd project_folder` command and then boot the server with the `gradle appRun` command.

The project configuration will begin and the port will also be informed to access the system (Figure 2).

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/02.png?raw=true)
**Figure 2:** Server initialized

The `gradle `can also be integrated as a plugin in the Eclipse IDE, the steps for this setting can be found on the site itself with the Gradle [Eclipse Pluing](https://docs.gradle.org/current/userguide/eclipse_plugin.html#sec:eclipse_configuration) documentation . In this case, the server can only be started with the Run button (Figure 3). 

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/03.png?raw=true)
**Figure 3:** Using the gradle plugin in Eclipse

After the server is started, in a browser, open the browser and access the address that was specified to open the system (Figure 4).

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/04.png?raw=true)
**Figure 4:** Accessing the system


# 5. Implementing new features

# 6. Product Generation



# 7. Conclusion

The steps and tips reported in this document have an easy-to-understand language to assist the inclusion and learning process of new team members. Following the suggested strategy, it is possible to develop SPL systems for the WEB platform. It is important to mention that this tutorial was tested only on Microsoft Windows 10 and Linux KDE Neon operating systems.

# 6. References

S. Apel, C. **Kästner. An overview of feature-oriented software development**. J. Object Technology (JOT), 8 (5) (2009), pp. 49-84


