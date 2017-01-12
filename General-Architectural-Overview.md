## StrangeIoC Framework
PictureMatching project follows a **Model-View-Controller** architecture, built on top of StrangeIoC framework. The project is structured according to the following diagram, with some degree of variation:
![StrangeIoC Architecture](https://strangeioc.github.io/strangeioc/class-flow.png)
PictureMatching is a single player game that requires no network, so there are no Web and Services modules.

## Ideals and Brief Architectural Explanation
This project strives to have objects to be self-contained as much as possible, minimizing interactions between objects unless absolutely necessary. This is done by using **Signal & Slots** pattern to communicate between objects, as well as between Views and Models. The use of StrangeIoC Command classes (Controllers as specified in the StrangeIoC Architectural diagram) is rare, because often a dispatched signal only affect very few classes and order of executions do not matter, so usually having couple of slots connected with that signal is sufficient. However, when the order of execution does matter or many classes are involved, a Command class is necessary.  

A more project specific architectural diagram:
![Architectural Diagram](https://github.com/rainybreeze777/PictureMatching/blob/master/GitHubPages/ArchitecturalDiagram.jpg)