# What are interactive command creators?

Interactive command creators are custom windows that can be accessed by selecting a module within `Compose message > Choose module`. It helps the users creating the input command for tp by simulating the module buttons / options that can be used.

# Implement interactive command creators

-Go to `src/CS/GUI/Modules` and create a file for your creator. (Please make the file name the name of the module! => `<moduleName>.cs`)

-Add a **static** class to the file with it's name being the name of the module

**Each of the variables mentioned below should be `public` (and `static`) and should be fields!**

-(optional) Add a `defaultMessage` variable (string) that the creator will set the tp message to by default when the it's initialised. If this variable doesn't present it'll be " ". (You don't need to add any reference to the ID, just the message)

-(optional) Add a method called `Init` that will be called when the creator gets initialised. (It can be used for ex. setting default variables)

-Add a `GuiElements` variable to the class (see below for more information)

-To change the current TP message modify the `TP.Message` variable (You can use `TP.AppendToMessage(string msg)` to append the `msg` parameter to the message) (You can get the module ID (integer) (if you need it for some reason) with `TP.moduleID`)

-A "Done" button will appear at the bottom of the screen that will close the creator but if you want to close it before the user clicks it (for ex. a custom finalize button) you can call the `TP.Done()` method

-(optional) You can change the text of the "Done" button by declaring a `string` variable called ˙DoneTextOverride`

-(optional) You can change the text of the "Send after done" checkbox by declaring a `string` variable called `CheckboxOverride` (The text will look like this: "Send after {CheckboxOverride}")

-(optional) Add a method called `DoneOverride` that will get called when the "Done" button is pressed (You need to call `TP.Done()` at the end, so it can be used to catch invalid inputs) (If you don't add this the button will simply call `TP.Done()`)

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