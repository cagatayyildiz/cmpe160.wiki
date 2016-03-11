# Getting Started

ObjectVisualizer is designed to be used by writing as few lines as possible while keeping it simple to add more components to it. Although there'll be steps describing how to use the framework, it is strongly encouraged to check out the examples in the test packages.

## Setting Up the Context

`ObjectVisualizerContext` is the main class that handle everything that is provided by this framework. At least one instance of it must be created. Upon construction, the context handles the creation of the required components. Inside a main method:

`ObjectVisualizerContext context = new ObjectVisualizerContext();`

adding this line will create a context object ready to be used. It is important to hold the reference, because every object that will be added to this context must be constructed with the context itself.

Multiple context initializations will result in more than one frame opening in one session. All frames are programmed to exit the application on close. So closing one window will exit the application which will close all the windows.

## Creating Objects

Base class for objects is `BounObject`.

By convention, all `BounObject`s should have at least one constructor with only context object as parameter. It is possible for an object to have more than one constructor. To see how to create your own `BounObject`s, please check [this](TBD) out.

The simplest object provided by the framework is `Label`. A `Label` can be created with this:

`Label label = new Label(context);`

or this:

`Label label = new Label(context, "Text that will be displayed inside the label");`

`context` parameter is a reference to the ObjectVisualizerContext object created on the previous step.
Objects may have different attributes than the `BounObject`. Some objects handle their basic attributes automatically. For example, `Label` handles the width and height attributes on it by itself according to the font size. To check out how these objects interact with these attributes and see what custom attributes they have, please check out their corresponding wiki page.

The `Label` we have created can be added to the context with this line:

`context.addObject(label);`

After execution of this line. The `label` will be added to the object list on the generation of the next frame.

## Using Animations
TODO: write information

## Using EventSystem
TODO: more info

TODO: add full sample code.

TODO: refer to a complex object.