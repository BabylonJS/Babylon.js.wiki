### Welcome to the... ###
# Babylon.js WebGL Game Creation System!##

Hi! This, the first of the Basic Series tutorials, is an introduction to some of the things you will need to know... in order to get the most out of this useful Javascript-based WebGL framework.  What is a framework, you ask?  You can think of a framework as a layer or wrapper.  A framework is a device that makes a complicated system (webGL)... much easier to use.

This tutorial is going to give you a large amount of information, in a very quick manner.  Many times, I will explain one way of doing something, but there will be other ways of doing it, as well.  I will let you discover those other ways, yourself.  Here, we will be telling you the quickest and easiest ways, determined by studying the traits of other new users of Babylon.js.

## The Browser ##
Simply stated, you will need to use a browser that supports WebGL and has Javascript activated.  Internet Explorer 11+, Firefox 4+, Google Chrome 9+, Opera 12+, etc.  WebGL is also honored by many mobile device browsers.  I will let you investigate the details of mobile webGL, but know that Babylon.js has many features designed with mobile webGL in mind.  Babylon.js also has features for full-immersion stereoscopic viewing and virtual reality head gear.

## Useful Links ##
| Clickable Link  | What you will find |
| ------------- | ------------- |
| [**BabylonJS Main Website**](http://www.babylonjs.com/) |  Many great demos and useful links near the bottom |
| [**BabylonJS Forum**](http://www.html5gamedevs.com/forum/16-babylonjs/) | Ask questions, help others, meet great friends |
| [**BabylonJS GitHub Site**](http://www.babylonjs.com/) |  Downloads, tutorials, and many links (scroll down when there) |
| [**BabylonJS API Documentation**](http://www.html5gamedevs.com/forum/16-babylonjs/) | A complete API map of all BabylonJS classes |
| [**BabylonJS Playground**](http://www.babylonjs.com/playground/) |  On-line white-boarding and basic scene testing site |
| [**BabylonJS Sandbox**](http://www.babylonjs.com/sandbox) | On-line site for testing .babylon files exported from modelers |

## Scene File Layout ##

Although we will not be covering basic scenes until the next tutorial in this series, I would like you to now SEE a basic Babylon.js scene file.  So here we go:

![](http://urbanproductions.com/wingy/babylon/misc/codepic03.jpg)

That is a BIG picture, isn't it?  This is a complete Babylon.js scene, using the 'single HTML file' method.  This single file method is not the only way to do it, but it is fast and easy.  I have colored important sections of 'the big picture' above, and we will now talk about each section.

### The External Includes - Red Section ###

'Includes' is not necessarily the best term to describe the red section of the big picture, but I will be using that term often in this tutorial.  Three external Javascript files are being included-into this scene.  

The first external include is hand.minified-1.2.js (often simply called hand.js) - a small Javascript framework that assists the Babylon.js cameras.  

The second external include is Cannon.js - an optional physics 'engine' that allows webGL objects to act like real life objects.  

The third external include is Babylon.js framework, our pride and joy.  

Each of these includes are JavaSCRIPT files, and so they are included-in by using HTML SCRIPT elements/tags.  The shown 'src' (location) of these files is at the Babylon.js web site folders, but later I will tell you how to put these files on your home hard drive if you wish, and include them from there.  They load-in faster when they are 'local', but you will need to change the 'src' URL once you have saved them locally.  I will show you how to do that soon.

### The CSS Styles - Blue Section ###
 Notice the blue section of the big picture.  That is the CSS (Cascading Style Sheets) styles used to make the scene's web page and its webGL canvas... centered and filled-out nicely in your browser.  Someday, you may want to 'externalize' these styles... by placing them in a sepearte file, possibly called styles.css.  Then you could remove the blue section from this HTML file, and use a HTML LINK element/tag... to include-in that separate CSS style document.  I will not be telling you how to do that, but there are plenty of documents on the web that will show you how to do that.  It is very easy.

### The Internal Include - Green Section ###

Here is the fourth HTML SCRIPT element/tag in the big picture scene file.  We used three SCRIPT elements/tags to do the external includes.  This one is an INTERNAL include.  Notice that it has no 'src' url.  That is because it is a section of Javascript code that YOU have written directly into this document.  Yes, YOU.  Now you are a Javascript programmer!

You could 'externalize' the entire green section, and possibly place it into a file called... 'myJavascript.js'.  Then you could remove the green section, and add one more EXTERNAL INCLUDE script element/tag that might look like this:
``` html
<script src="./jsfolder/myJavascript.js"></script>
```
But you need not concern yourself with that, at this point.  Externalizing your Javascript is often done when you have written LOTS of Javascript code.  Externalizing your code into separate files helps your project be organized, but it is not necessary this early in your webGL adventures.  The JS code you see inside the green section... will be talked about soon.  Mainly, I would like you to study the big picture, and see how the single HTML file method of creating Babylon.js scenes... is structured.  I want you to try to visualize and somewhat memorize... this scene file's 'layout'.

### The createScene() Function - Purple Section ###
The purple section of the big picture... is the createScene() 'function'... a Javascript 'function'.  It is the most important section of a 'single HTML file' Babylon.js scene.  You are not required to use a createScene() function in your Javascript code, but please do... in these early days of your webGL learning.  I have some magic to show you... that is available if you keep most of your scene code... inside a function called createScene().  (Like the one shown in the big picture.)

Inside the createScene() function (the purple section)... we will be doing the actual Babylon.js commands and directives that cause beautiful webGL to happen.  The rest of the big picture sections... are simply helpers and preparations... for the fantastic purple section... the createScene() function.  Remember its name, because I will be mentioning it often in many Basic Series tutorials.  It will become your best friend... this I can promise.

## A Visit To The Playground ##
We have worked hard and learned much, so we deserve some playground time, at the Babylon.js Playground web site.

## [BabylonJS Playground](http://www.babylonjs.com/playground/#QKQHS) ##

You might want to open that in a new window or new tab, so you can toggle back and forth between here and there.  See the 'createScene' function in the left-side code editing window?  Does it look familiar?  It is the very same code from the purple section of the big picture (but with a couple of word-wrapped lines).  Now you understand why the createScene() function is an important section.  It is somewhat portable.  You can copy createScene functions to/from the playground editor, and to/from your home scene files.

Let's pretend that you have been working on a scene file at home, and after many tries, you just cannot get it to work properly.  You could copy your home createScene() function, then visit the playground, press its **CLEAR** button to empty its editor window, and then paste YOUR createScene function into the editor. Press the playground's **RUN** button and see if it works.  If it does not work, you can do some changes in the editor window, and hit **RUN** again... and again, and again.  Experiment with it there, and if you still cannot get it to work, you can press the **SAVE** button.  When you do that, the playground will give your scene a unique URL.  It will look something like this:

## http://www.babylonjs.com/playground/#QKQHS ##

Now you can bookmark that unique url, and then head to the Babylon.js forum at:

## http://www.html5gamedevs.com/forum/16-babylonjs/ ##

There, you can start a new topic, give the URL to your broken playground createScene function, and ask others if they will please visit your playground scene and help you figure out what is wrong with it.  This is called white-boarding.  It is an easy way to allow many people to work on your createScene() and help you figure out what's wrong.  See how the createScene() function is 'portable'?  You took it from your home, to the playground, then played with it there for awhile.  Then, if needed, you clicked the playground's **SAVE** button, which gave it a URL, and then you went to the forum and showed that URL to others, and asked for their help.  Handy, huh?  We think so.

## More About The Playground ##
Once again let's visit the saved playground scene that I sent you to, above.

## http://www.babylonjs.com/playground/#QKQHS ##

This time, I would like you to press the **Get .zip** button.  The playground will open a small panel allowing you to download this scene.  Save the zip file in some new empty folder on your home computer.  Now use an UNZIP utility program to unzip it.  Notice that there is one file, called index.html.  Please load that file into a text editor or programming editor.  Does it look like the big picture above?  Sure it does.  ANY scene from the Babylon.js playground, including its pre-installed demo scenes, can be brought to your home with the **Get .zip** button.  Most of them will look very similar to the big picture, above.

A tutorial for the Babylon.js playground can be found at...

## https://github.com/BabylonJS/Babylon.js/wiki/The-Playground ##

Wow, this is a lot of information, isn't it?  You have learned what a scene file (the big picture) looks like, you have learned about its important createScene() function and how copy'n'paste portable it is.  You have seen a createScene() function in the Babylon.js playground, and you have been introduced to its RUN, SAVE, and Get .zip buttons.  You are becoming a Babylon.js TOOLS expert.  When I say 'tools', I mean... you have learned the things that SUPPORT the createScene() function.  Are you ready to engage in learning some things about the code that is used in a createScene() function?  I knew you were.

## Diving into createScene() ##
 
I would like you to visit the Babylon.js Playground once again (open in a new window or new tab, if possible), but this time we will visit its base url at:

## http://www.babylonjs.com/playground ##

Notice the button that is currently labeled **Basic Scene**.  (It is actually called the Scene Selector button, but it is currently LABELED 'Basic Scene')

Click on it, please.  Notice that there is a wide variety of pre-installed scenes (createScene functions).  Feel free to select any of them.  Tour them, drag your mouse around on them, and even change the code in the editor and hit **RUN** again.  You cannot damage the pre-installed scenes, even if you hit **SAVE**.  You are TRULY in a playground of Babylon.js scenes, and you can see MANY createScene() functions in action.  AND, you can use the **Get .zip** button on any of these playground demos, and take copies of them for your home collection.  Handy, yes?

Now for the good stuff.  Every createScene() (every scene)... in Babylon.js... generally REQUIRES three things.

**1. A Camera.**  The three most commonly used TYPES of cameras... are ArcRotateCamera, FreeCamera, and TouchCamera.  There are many types of camera available in Babylon.js, but these three are the most common.  ANY number of cameras can be coded into a scene, but only one of those cameras... is the 'active camera'.

**2. A Light.**   There are 4 basic types of lights available in Babylon.js.  They are PointLight, SpotLight, DirectionalLight, and HemisphericLight.  ANY number of lights can be coded into a scene,  but only the first 4 lights in the scene's lights list... will be used by the scene.

**2. A Shape.**  A shape is also called a **mesh**.  Every scene needs something to be viewed, right?  Cameras are invisible, and so are lights.  Every scene needs a mesh, or many.  There is no limit to the number of mesh in your scene.  A mesh can be one of the many shapes that are built-in to Babylon.js, or it can be a shape that you plotted yourself using Babylon's vertexData system, or it can be a mesh that has been 'imported' into the scene... from a modeling package such as Blender or 3D Studio Max.

You can learn many more things about Babylon.js scenes... in the other Basic Series and Advanced Series tutorials and wikis.  And don't forget to look at the 'createScene()' functions of the playground's pre-installed demo scenes.  The Babylon.js playground is a learning wonderland, and it is a whole lot of fun, too.

## My New Friends - .position and .rotation  

As you toured the Babylon.js Playground demo scenes, you surely saw some .position and .rotation values being used/set.  These two mesh properties are used very often.  They allow you to place a mesh in a certain place and orientation... within the scene.  

**POSITION** - Every mesh is POSITIONED in a scene... using X, Y, and Z settings.  You can think of the .position property... as the mesh's LOCATION.

**ROTATION** - Every mesh is ROTATED in a scene... by setting the amount of spin around the shape's X, Y, and Z axes.  Picture a box, with a rod stuck through every side and coming out the opposite side.  There are 6 sides to a box, so there would be 3 rods, and X rod, a Y rod, and a Z rod.  Rotation is the amount of spin... around each of these invisible rods.  

Let's take a look at a playground scene that I once created and saved:

## http://www.babylonjs.com/playground/#1DBXNA ##

