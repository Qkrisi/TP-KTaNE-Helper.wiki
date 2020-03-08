# What are interactive command creators?

Interactive command creators are custom windows that can be accessed by selecting a module within `Compose message > Choose module`. It helps the users creating the input command for tp by simulating the module buttons / options that can be used.

# Implement interactive command creators

-Go to `src/CS/GUI/Modules` and create a file for your creator. (Please make the file name the name of the module! => `<moduleName>.cs`)

-Add a **static** class to the file with it's name being the name of the module

-(optional) Add a `defaultMessage` variable (string) that the creator will set the tp message to by default when the it's initialised. If this variable doesn't present it'll be " ". (You don't need to add any reference to the ID, just the message)

-Add a `GuiElements` variable to the class (see below for more information)

-To change the current TP message modify the `TP.Message` variable

-Add a dictionary entry to the dictionary that can be found in `src/CS/GUI/ModuleTypes` (called `ModuleTypeDict`) with a key of the module's name and a value of the type of the command creator (`typeof(CreatorClass)`)

## The `GuiElements` variable

Type: Two-dimensional `GuiElement` array (`GuiElement[][]`)

Each elemenet is either a `GuiElement` array or a `GuiRow` (or combined :P) array (no difference between them). These will be the rows on the window.

Example
```cs
public static GuiElement[][] GuiElements = new GuiElement[][] 
    { 
        new GuiRow[] {new SomeElement(arguments), new SomeElement(arguments)},
        new GuiRow[] {new SomeElement(arguments), new SomeElement(arguments)}
    };
```

In the rows every element should be any of the classes listed [here](https://github.com/Qkrisi/TP-KTaNE-Helper/wiki/Command-Creator-Classes)