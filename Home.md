
# Motivation

The unix philosophy [Do one thing and do it well](http://en.wikipedia.org/wiki/Unix_philosophy) guides the node ecosystem, it is not surprising that web developers are starting to adopt this approach as well. One of the [downsides](http://www.johndcook.com/blog/2010/06/30/where-the-unix-philosophy-breaks-down/) to the unix philosophy is the amount of dependencies you need in order to create a complex application.

In contrast to the battle harden [npm](https://www.npmjs.com/) that rule the land of commonjs packages, managing web dependencies is less straightforward. The current heavyweight champion for web dependencies package manager is [bower](http://bower.io/), it has many [problems](http://blog.versioneye.com/2014/01/30/problems-with-package-managers-bower-edition/), but aligning with the unix philosophy we aim to address only one.

#Goal

Our Goal is to managed web dependencies without the use of the `bower.json`, personally I prefer no to use configuration files, more specifically I think that web dependencies should be resolve in one of the stages of the build process, giving us the ability to manage the project web dependencies according to the run environment - local/test/dev/prod etc'.

#Methodology

As mentioned earlier we follow the unix philosophy which emphasise strings stream inputs and outputs, meaning our program input and outputs strings stream, this also fits well to the [gulp](http://gulpjs.com/) ecosystem. Following the [KISS principle](http://en.wikipedia.org/wiki/KISS_principle) we choose pipe the stream as is (at least in this early stage).

The first problem we tried address was where to place the meta data bower needs for resolving the dependencies, basically where to place the package names. There were two solutions for that, assigning it as a configuration or embedding it within the input streams as parameters.

    
#Solution
 