# Goals of this research platform

This document contains a non finished list of points that should be resolved by this research platform. Since there is a lot wrong with the tools we have today, how they work together and how they solve our problems the ideas in this document describe as a whole a new model that, once it is implemented, can move productivity - as I imagine it - a big step forward.

### There needs to be a single unified interface for all tools

### IDEs and Browsers need to be unified

### Documentation needs to be available in the IDE and not just in the browser or in any separate tool

### It should be possible to display literally everything in any way we like

### Modal navigating

Vim showed the strength of modal editing: Simple editing operations can be combined to more complex ones. This is powerful since it avoids the learning of endless of key combinations. Once one finds a way to split a complex operation in more trivial tasks, it is easy to express the problem in Vim.

I think modal navigating is the next step forward. Instead of limiting it to text operations (modal editing), it should be possible to control the entire application in a modal way. Modal navigating more or less means that we can switch to different displaying modes, which all can have different functionality associated to them.

Example: The most important Vim modes `Insert`, `Normal` and `Visual Selection` would be available in the well known way. An user could display the execute git commands of an arbitrary repository and display their results in the text editor. However this is not always the most efficient way to display and even edit the result. In case we display the git history, it would be useful to switch to a git history view, which can display the history as a real graph and not only as a simulated graph in the editor. This git history view would be a new mode, which not only allow displaying but can also allow editing either through key combinations or through drag & drop of commits, branches or tags with the mouse.