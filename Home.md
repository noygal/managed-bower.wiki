
# Motivation

As the philosophy [Do one thing and do it well](http://en.wikipedia.org/wiki/Unix_philosophy) is one of leading approaches at the node ecosystem, it is not surprising that web developers started to adopt this approach as well.

In contrast to the battle harden npm that rule the land of commonjs packages, managing web dependencies is less straightforward. The current heavyweight champion for web dependencies is bower, it has many [problems](http://blog.versioneye.com/2014/01/30/problems-with-package-managers-bower-edition/), but on this project we aim to address is the **wire** problem.

#Goal

Our first aim is to managed web dependencies without the use of the `bower.json`, in general I prefer no to use configuration file, more specifically I think that web dependencies should be resolve as part of the build process.

#Solution  
 