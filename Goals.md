# Goals of This Research Platform

This document contains a non finished list of points that should be resolved by this research platform. Since there is a lot wrong with the tools we have today, how they work together and how they solve our problems the ideas in this document describe as a whole a new model that, once it is implemented, can move productivity - as I imagine it - a big step forward.

### Unified Interface

The universal idea is that there should exist only one tool. There shouldn't be a distinction in user area between IDEs, documentation tools, build tools, the command line compiler, the formatting tool, linting tools etc. Of course in developer area these tools should still be different but for users it is a good decision to not care about the differences.

In the following there is an overview of the architecture:
```
+--------+   +--------------+   +---------+   +--------------+   +-------+
| Editor |   | Command Line |   | Browser |   | IDE Frontend |   | <...> |             (presentation)
+---+----+   +------+-------+   +----+----+   +------+-------+   +---+---+
    |               |                |               |               |
    +---------------+----------------+------+--------+---------------+                 (protocol)
                                            |
                                  +---------+--------+
                                  | Tooling Platform |
                                  +---------+--------+
                                            |
     +----------------+-----------------+---+----------------+----------------+        (protocol)
     |                |                 |                    |                |
+----+-----+   +------+------+   +------+-----+   +----------+--------+   +---+---+
| Compiler |   | IDE Backend |   | Build Tool |   | Command Line Tool |   | <...> |    (backend)
+----------+   +-------------+   +------------+   +-------------------+   +-------+
```

As one can see, all tools in the backend layer are hidden between an unified interface, which is used by different tools in the presentation layer. The presentation layer is meant to be lightweight. It should mostly provide rendering, displaying and user interaction logic. All the data should be stored in the backend layer, were it can easily be shared between multiple frontends.

### Unite Editor with Browser

Browsers have become powerful platforms - they are finally able to handle the needs of a complex application like an IDE. Not only can they display an editor, they can also render all sort of things - from 2D images to 3D games. Obviously we want to have this power in our IDE. Rendering the commit and branch history of a version control system as a real graph and not just as some ASCII text, rendering the dependency relationships of the classes in our application as a 3D star universe or directly editing the rendered HTML output of our Markdown code are only some of the possibilities modern Browsers can give us. We could literally display everything in any way we like.

Nevertheless, these features don't come for free. If we would implement these features poorly slow performance and huge memory usage would be the result. This is the point where the unified interface to our tooling infrastructure comes to mind. The data would be stored in the backend in an efficient and distinct way. Mapping functions need to be responsible for converting user actions in the UI that operate on rendered data to a internal distinct representation and back again to the rendered output once the internal data changed.

In order that such a mapping can work at all, everything needs to be treated as an editor. Navigating through a text file or editing it should make no difference to navigating or editing a directory explorer or the history view of a VCS. By wiring the mapping functions, which convert from rendered content to internal one and vice versa, we could switch between an arbitrary number of representation on the presentation layer, without changing the representation of the internal data. This is depicted by the following picture:

```
         +------+   +-------------------+   +-------+   +-------+
         | Text |   | Rendered Markdown |   | Graph |   | <...> |
         +--+---+   +---------+---------+   +---+---+   +---+---+
            |                 |                 |           |
            +-----------------+---------+-------+-----------+
                                        |
                            +-----------+-------------+
                            | Internal Data Structure |
                            +-----------+-------------+
                                        |
    +-------------+-------------------+-+----------------+---------------+------------+
    |             |                   |                  |               |            |
+---+--+   +------+------+   +--------+-------+   +------+------+   +----+----+   +---+---+
| File |   | Remote File |   | Multiple Files |   | Web Service |   | Process |   | <...> |
+------+   +-------------+   +----------------+   +-------------+   +---------+   +-------+
```

As one can see, it doesn't matter how and where a file is stored. There is one single data structure that allows different representations to synchronize their state. It no longer matters if a text editor really represents text, it could also represent rendered HTML code or rendered Markdown code. With this model it is trivially possible to even render different parts of an editor in different ways. A string literal that contains a SQL query can be rendered with SQL highlighting, while the rest of the document are still highlighted by the host language. A doc comment could be converted to HTML and then directly displayed and edited in the editor - users no longer would have to learn and use the data representation that can be understood by the parser of the doc comment.

### Fuse Documentation Tools with IDE Functionality

Nowadays documentation tools are far away from being as good as they could be. There are a few central aspects which should count:

1. Central interchange platform for all sorts of contributions
1. Documentation needs to be available directly in the IDE
1. Documentation needs to be interactive
1. Built-in quality management

#### Central interchange platform for all sorts of contributions

This point is a huge milestone and not easy to implement, but absolutely necessary if the subsequent points need to be moved to reality. Instead of forcing every user to host their own website with their documentation, they should all contribute to a single system, which potentially can remove huge contribution barriers.

```
+---------+   +---------+   +---------+
| User 11 |   | User 12 |   | User 1N |
+---+-----+   +---+-----+   +---+-----+
    |             |             |
    +-+-----------+-------------+
      |
+-----+--+   +----- --+   +--------+   +--------+
| Orga 1 |   | Orga 2 |   | User 1 |   | Orga N |
+--------+   +--------+   +--------+   +--------+

+---------------------------+
| Central Interchange Point |
+---------------------------+

```

Very good and popular examples that show that such a central interchange point is an important feature are StackOverflow and Github. They both revolutionized how communities are organized and how they keep their data. In contrast to these examples, the central interchange point, which I suggest, should support a decentralized model because it need to be available locally, i.e. without Internet access, and may also be hidden behind organization structures, which is both difficult to do if there is only once single central point that keeps all the data. Instead, there should exist some last instance, which at least caches all the public data and some earlier instances, which act mostly as load distribution points but whose data needs to be synchronized with the most central node. This model is similar to how package management for most Linux distributions works, where everyone can contribute packages through third party hosts, but at least there exists a central system that keeps the nodes organized.

#### Documentation needs to be available directly in the IDE

This point should be straightforward to implement once the IDE is fused with the browser and the interchange platform exists. It would give us the possibility to integrate documentation transparently into IDE functionalities. Modern IDEs provide a lot of useful features like type searching, type hierarchies, code editors, diff viewers and so on, which are all useful features for a documentation tool. Reimplementing them should not be necessary, in fact it is mostly not even done because it would require to much resources to implement all of theses features.

By sharing the IDE implementations with the documentation tools, no further reimplementation of core functionality would be required - instead all resources can be put into user experience regarding displaying data and interacting with it. On the other side, once documentation tools operate on the same data structures as IDEs do, all of the powerful documentation interaction functionality would be available in IDEs. In short, both worlds would profit immensely.

#### Documentation needs to be interactive

StackOverflow showed that static documentation is not enough. Most programming languages generate code documentation out of strings or comments that are embedded in the source code, which is exactly the opposite of interactive or dynamic content. While the documentation can be easily changed when the sources are available, regeneration of the mostly HTML part is still costly. Also, since writing access to the sources is required in order to improve the documentation, most people can't or won't do it. StackOverflow showed how to do it. Everyone who has a StackOverflow account can change the help to improve the content. A built-in reputation system and up- and downvoting functionality form a quality management system, which filters out wrong or just bad content. Since StackOverflow works so well, the default code documentation tool of a programming language should work in a similar way.

But we can go one step further. Documentation does not only mean code documentation, it also means code examples, user and developer documentation, tutorials, books, questions and answers on StackOverflow or on mailing lists, personal homepages and so on and so forth. Everything that relates to a project is documentation. Right now, all existing programming languages have the same problem: They require a huge implicit knowledge base. As a user you have to know a lot of different sources to get documentation and finding these sources often is a process that takes years, in fact this process never finishes because old sources get removed and new sources get added. Today, search engines fill the gap of finding these sources but most search engines have one problem: They do not understand data in a semantic way. You can not tell your search engine what exactly you are looking for. An IDE however has way more semantic knowledge - obviously we want to built tools that support an information search with all of this knowledge. However, getting there is not easy and is explained in the subsequent points.

#### Built-in quality management

A platform where a lot of people contribute needs some form of quality management of the content. It can be an automatic one, a manual one or a mix of both. The automatic approach has limitations, since computers do not understand information in a semantic way. With heuristics it would be possible to filter out especially spam content but a manual approach is for sure required for everything that goes beyond that. The principle behind StackOverflow, which relies on up- and downvoting and volunteers that sort out reported content, works very well and therefore should also be supported.

TODO

### Decentralized Content Hosting Platform for Semantic Information

Usually both users and content creators have to use question and answer sites (Stackoverflow, ...), code hosting sites (Github, ...), library hosting sites (Maven Central, ...), personal documentation (Github sites, other hosting platforms, ...), mailing lists, forums, social networks or search engines in order to provide or find content. It is a huge problem that there exist no tool that can access all of these sites at once. Search engines come closest to a central content finding platform but they have the problem that they can't provide semantic information.

TODO

### Modal Navigating

Vim showed the strength of modal editing: Simple editing operations can be combined to more complex ones. This is powerful since it avoids the learning of endless of key combinations. Once one finds a way to split a complex operation in more trivial tasks, it is easy to express the problem in Vim.

I think modal navigating is the next step forward. Instead of limiting it to text operations (modal editing), it should be possible to control the entire application in a modal way. Modal navigating more or less means that we can switch to different displaying modes, which all can have different functionality associated to them.

Example: The most important Vim modes `Insert`, `Normal` and `Visual Selection` would be available in the well known way. An user could display the execute git commands of an arbitrary repository and display their results in the text editor. However this is not always the most efficient way to display and even edit the result. In case we display the git history, it would be useful to switch to a git history view, which can display the history as a real graph and not only as a simulated graph in the editor. This git history view would be a new mode, which not only allow displaying but can also allow editing either through key combinations or through drag & drop of commits, branches or tags with the mouse.

Given that it is useful to understand different modes as specializations or as abstractions of other modes, modal navigating can be referenced in a more user friendly way as zooming with the two operations of zooming in and zooming out to different levels. On the most outer level, we would be in a "universe" mode, which would give an overview of the current project. It could list the root directory structure, the root package or module structure and other semantic information about the project like the information of the build tool, the name of the project, the contributors or stats. From there we could zoom in to the list of packages or modules, which would enable refactoring support and editing functionality on the text. The next zoom level could be a class or file structure. The classes could be displayed in an UML like way as rectangles, with dependency relationships to each other. From here one could do further zooming to class member level, to expressions level and even to single tokens. As can be seen, each level provides different functionality and displaying/rendering variants.

### Modular Architecture

- Scaling platform by the need of the user. IDE users have different needs than editor-only users.
- Trading platform for modules

TODO

### Semantic Web

TODO

### Resource Identifiers and Resource Components

TODO

### Scalable and Reactive Platform

The platform shoudl be interesting to minimalists, i.e. users that already use editors like Vim, Sublime Text etc. in their daily lives but also to out-of-the-box-experience users, i.e. users of IDEs. On the one side additional features shouldn't slow down editing experience or even block users until the IDE has done its job. On the other side a minimal installation should always be able to be upgraded to a more powerful IDE.

TODO