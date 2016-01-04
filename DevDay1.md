# Dev Day 1

The project was started by my interest and curiosity to try out some software development technologies.
I have recently read several blogs and articles on user stories, microservices, UML or modeling driven approaches, programming languages. They cover a broad spectrum of activities during a software development and I wondered how they may work together in a little software project.

Dev Day 1 only contains some initial activities: 
* Setup Github - account, issue tracking, and wiki
* Learn basic markdown
* Description of tool selections

It is worth to note that these ramp up activities output basically text framing the project idea. It took quite some time and should not be underestimated.

## Background 
My first idea was to put them together and simply hack some tutorial examples. However, a better experience is gained to run through the basic software development activities. Finally, a documentation of this experience helps to understand some decisions and to find out how disparate technologies work together in a dev environment.

Some technologies / approaches I found interesting
* [user stories](DevDay1#user-story-mapping)
* rapid software development using [UML](DevDay1#uml)
* [microservices](DevDay1#microservices)
* Github based [software versioning](DevDay1#github)
* Kanban styled [issue/activity tracking](DevDay1#issue-tracking)
* [automatic test generation](DevDay1#unit-test-generation)
Some of them I have already used, but often in single instances and not throughout an entire project. 

## GitHub
GitHub was chosen to host all projects artifacts. This includes, documents, descriptions, code. It is a nice tool for software version control and provides support for a lot of related software activities. Account setup was easy apart from choosing a cool user name. #-)

Markdown was easy to learn. However, I took me a some back and forth to familiarize myself with the corresponding rendering of some markups.

### Repo organization
I intent to use github to store other software projects, too. I found that there is an [ongoing discussion](http://stackoverflow.com/questions/11852982/arrange-repositories-in-folders-on-github) on how to organize a large set of different repositories someone may create over time. 
There is no final conclusion. So, I decided to go for a flat structure, e.g. each software project gets its own repo. In the future, GitHub may introduce a feature to structure these repos hierarchically.

### Issue tracking
A feature required to track and trace concrete work items. I did know [Trello](http://www.trello.com) before and I am a fan of this type of organization. I learned that there are similar approaches for Github, namely [waffle.io](http://waffle.io). There is also the possibility to connect Trello with Github, i.e. Trello cards become Github issues and vice versa and stay in sync when they change their status. The easiest way is to get a Trello business account (paid account), because Trello supports Github. There are other approaches to achieve this with the free Trello accounts. Just search github. However, I didn't want to spend too much time on the setup and went to waffle.io, which nicely and tightly integrates with Github. 

### Dev Journal
Github also contains the [wiki pages](Home) for this development journal documenting my activities.

## Tools
The ultimate promise of using tools and processes is to develop better quality software faster. This establishes a software engineering process. 
In most software development activities it is crucial to find the right trade-off to what extend a single tool is used. Although UML can be used to specify a software system in detail, the expected result is code and not the best UML model. Software tests are important, but how quickly can someone create some basic _valuable_ unit tests automatically. Finally, a question I was most interested in was how smoothly can these different tools used together. In practice, we see a lot of changes during the development. Using tools might make it more difficult to adapt to these changes, keeping artifacts in sync or trace modification. 

### User story mapping

I want to use user stories to describe the application. It should also serve as an approach to communicate the application to other readers. It is not a replacement for requirements, but I also don't want to write a formal list of requirements. It is unclear to me, whether it is possible to compile a list of functional / non-functional requirements during the project using user stories. The BattleShip game has simple and well-known rules. This enables one to recognize requirements or to find gaps. My hope is that story cards, recorded tasks/issues, and graphical model may somehow form the requirements. However, this strongly distributed list makes it difficult for someone to compile a list.

There are some tools out there supporting cranking out user stories for an application. However, in the first step it is recommended to use plain boards and cards or post-its. An often cited tool is [Trello](http://www.trello.com). However, it is limited in its ability to slice stories. I decided to give [StoriesOnBoard](http://storiesonboard.com/) a trial. 

It remains an open question how tightly the user stories or concrete requirements should integrate with issue tracking. Such an integration would enable a better tracking. There are [other opinions](http://forum.terasology.org/threads/organizing-all-the-things-with-waffle-io-trello-and-maybe-some-bounties.1173/) saying that tools like Trello and issue tracking are used for completely different things. Therefore, a transformation from Trello cards in GitHub issues is not applicable. 

**A reminder:** User stories serve for understanding or communication between different parties. They are not requirements. Issues/Tasks are not requirements or stories as well. So, it is not sufficient to take a card's text and put it into an issue. The level of granularity and the meaning are different as well. So, the step from stories cards to issues may still be a larger one. 

Currently, storiesonboard integrates with Trello, enabling the generation of concrete tasks/issues from stories to Trello cards, which are considered as issues. In the future, storiesonboard may also integrate with waffle.io.

### UML 
Actually, I wanted to document and partly generate the software's domain model using UML. My current favorite tool is [StarUML2](http://staruml.io). In my experience, during the software development, the UML artifacts and the code will disparate more and more. It makes UML models basically useless for documentation apart from the very basic ones like context diagrams. For the latter one, we do not really need UML. 

#### UMPLE
However, about half a year ago I found [UMPLE](http://umple.org). It integrates nicely with Eclipse. The tutorials look promising. One the one hand, one has a graphical model, e.g. for understanding and documentation, and on the other hand it generates Java codes. UMPLE aligns strongly programming and modelling. Both, model and code will stay better in sync. The downside is that generated code should not be changed manually. I'm keen to see how practical this is.

#### State charts
I also love the idea of generating some behavior from UML statecharts. The motivation is to separate better the behavior from the structure. This might enable that parts can be better tested or simulated. A software can be designed this way as the article on [state based programming](https://en.wikipedia.org/wiki/Automata-based_programming) in Wikipedia suggests. I don't know how practical the approach is for my purposes, so let's try. 

A [stackoverflow discussion](http://stackoverflow.com/questions/1422480/graphical-finite-state-machine-editor) lists some tools. I looked in more detail into [Yakindu's statechart tools](http://www.statecharts.org/), where one can graphically design, simulate and generate code from the state machines.

### Microservices
This a current hype topic. Lot's of articles and blogs discuss this type of architectural style. A good intro is [Fowler's article](http://martinfowler.com/articles/microservices.html), as well as his [criticism](http://martinfowler.com/bliki/MonolithFirst.html) and an [interesting reply](http://martinfowler.com/articles/dont-start-monolith.html) by Stefan Tilkov. It's a very lively topic.

In a microservice approach, the _application_ is decomposed in self-contained services which interact via simple protocols, e.g. REST. A microservices based application is inherently a distributed application, even if it runs on a single computer.
The approach itself does not require a specific tool or technology. However, there are technologies out there supporting developers when using this style, e.g. performing service discovery, dealing with the consequences of distributed computing.
A very interesting tool I found in my research is [Jolie](http://www.jolie-lang.org/). Jolie stands for Java Orchestration Language Interpreter Engine. Its website summarizes the concept as follows

> Jolie crystallises the programming concepts of microservices as native language features: the basic building blocks of software are not objects or functions, but rather services that can always be relocated and replicated as needed. Distribution and reusability are achieved by design.

Decomposing an application in manageable parts is always a good engineering approach. Let's try Jolie.

### Unit Test Generation
Software tests adhere to software quality. However, writing tests is always pain. ;-) The Test-first approach enforces the writing tests, but it still isn't fun. Generating a basic and _valuable_ set of unit tests is a great idea. I may not only add to bug finding, but may contribute to regression testing. Incrementally developed software may strongly benefit from it. Finally, it is more fun to adapt some parameters and define test values and let the computer do the work than writing complete tests. Two free tools I found very promising
* [Randoop](https://randoop.github.io/randoop/)
* [Evosuite](http://www.evosuite.org/)

Clearly, automatic test generation is not complete. A recent [scientific publication](http://homes.cs.washington.edu/~rjust/publ/unit_test_generation_effectiveness_ase_2015.pdf) found bug detection rates of more than 50% using a combination of various automatic approaches. However, only 19.9% of generated test suites have found bugs, i.e. 80% of all test suites did not contribute to bug finding which renders them redundant. 
Despite the low detection rate, no one likes to start from scratch when writing tests. Maybe automatic test generation lowers the entry barrier and motivates me to write other unit tests. Still, in my opinion these frameworks may perform well for regression testing. 

## Development Environment
Java will be the primary programming language. [Eclipse](https://eclipse.org/) will be the primary IDE, because for most of the aforementioned technologies there is an Eclipse pluging available.

The development environment should be isolated from the rest of the system. I want to reproduce and share the environment. Some type of virtualization is therefore required.

[More information](DevDay2) in the development environment.
