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

To exemplify the deployment of a new feature in the system, we used the example of the Winner feature with its alternative daughter features WinnerScore and TimeWinner. Follow the steps listed below to add a new feature:

**1. Access the file `model.xml` (at the root of the project) in the Feature Diagram view**

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/05.png?raw=true)

**Figure 5:** Feature Model Preview Mode

**2. Add feature in Model Feature**

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/06.png?raw=true)

**Imagem 6:** Adding features to diagram

**3. Implementation**

The design was done following the Model-view-controller (MVC) standard. For the Feature Winner example, a model entity, a business class (model), three html (view) pages and three controller files corresponding to each screen were implemented. the modified files list was specified in Table 1. The list with modified files was specified in Table 1.

**Table 1:** Files modified for the implementation of Winner Score and TimeWinner

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/Tabela.png?raw=true)

On lines 18 to 26 of the source code of the Bets entity shown in the figure down below, you can see the use of conditional compilation for alternative features. This means that lines 19 and 20 will only be compiled if the WinnerScore feature configuration is selected, in the same way for line 25 that depends on the Feature TimeWinner. The getters and setters methods were also included in the conditional compilation.

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/07.png?raw=true)

**Figure 7:** Code snippet of the Bet.java file with compilation conditional of alternative features

In the controller must also be specified the features that are not mandatory, that is, variable features. Since mandatory features will be present on all line systems, they do not need to be annotated in the code.

In Image 8, `the onSubmit ( )` method may behave differently depending on the configuration you have defined. If the bet is on a leaderboard, lines 64 and 65 will be compiled and the leaderboard entered by the user will be set to the betting object. If the product contains the TimeWinner feature, the TimeApost attribute is set by the option chosen by the user. On the other hand, if one of the features is not configured, its attributes will not be created, since they were not compiled conditionally in the model classes. 

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/08.png?raw=true)

**Figure 8:** Code snippet of the BetPage.java file with compilation conditional of alternative features

The conditional compilation for the html files is also done using the same structure that was annotated in java (`// # ifdef Feature`), but within the comment tag in html, for example: `<! -- // # ifdef Feature -->` See Picture 9.

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/09.png?raw=true)

**Figure 9:** Code snippet of the BetPage.html file with compilation conditional of alternative features

The process of analysis and scanning is being done by Antena, which runs through the java and html files, identifying the code snippets with the ` #ifdef` and `#endif` and remove or add them as needed.

# 6. Product Generation

After the features are implemented in the system with their respective compilation identifiers, it is possible to generate the products of the line. To do so, you must choose the desired configuration in the `default.xml` file, located in the configs directory (FigureI 10).

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/10.png?raw=true)

**Figure 10:** Default configuration of products

Then select the project, right-click and select the _FeatureIDE_ option, choosing the item _Product Generator_ (Figure 11).

![](https://github.com/tassiovirginio/bolaospl/blob/master/images/DeveloperDocumentation/11.png?raw=true)

**Figure 11:** Feature Generation by Feature IDE

The products will be generated in the `products `directory, located at the root of the project. To run a product, access the desired product folder from the terminal and enter the `gradle appRun` command.

# 7. Conclusion

The steps and tips reported in this document have an easy-to-understand language to assist the inclusion and learning process of new team members. Following the suggested strategy, it is possible to develop SPL systems for the WEB platform. It is important to mention that this tutorial was tested only on Microsoft Windows 10 and Linux KDE Neon operating systems.

# 6. References

S. Apel, C. **Kästner. An overview of feature-oriented software development**. J. Object Technology (JOT), 8 (5) (2009), pp. 49-84


