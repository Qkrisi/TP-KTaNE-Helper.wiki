Here you can find each of the current GUI classes listed with their arguments

If an argument has a default value that means it's optional

For arguments that have a default value of null, it means that that property of the gui element will have its default value

The arguments are in giving order in the table

Every Gui class has a `GuiElement` property which returns the control element that it creates.

# Argument objects
| Name | Type | Descrtiption |
| ------------- | ------------- | ------------- |
| ImageSource | `enum` | Indicates what kind of source you use (`URL` of `File`) |
| GuiBackgroundImage | `class` | Background image for usable classes that uses it <br> <table> <thead> <tr> <th>Argument name</th> <th>Type</th><th>Description</th></thead> </tr> <tr> <th>imageType</th><th>`ImageSource`</th><th>Indicates the source of the image for the `source` argument</th></tr> <tr><th>source</th><th>`string`</th><th>Source of the image (URL or File depending on `imageType`) If it's from file it searches for the given path in `src/IMG`</th></tr></table> |
| UpDownFormats | `enum` | Used by `GuiUpDown` (Will be only visible in the element not in it's variables) <br> <table> <thead> <tr> <th> Enum element </th> <th> Description </th> </tr> </thead> <tr> <th> Currency </th> <th> The currency depending on your region will be attached to the Value </th> </tr> <tr> <th> FixedPoint </th> <th>A <a href="https://en.wikipedia.org/wiki/Fixed-point_arithmetic">fixed point</a></th></tr><tr><th> General </th> <th> Just a number :P </th> </tr> <tr> <th> Number </th> <th> A number formatted by thousands separator </th> </tr> <!--tr> <th> Percent </th> <th> A perentage (With a percentage sign) </th> </tr--> </table>

# Usable classes as creator elements

Each of these classes have a `Show()` method that shows the element and a `Hide(bool Render)` method that hides the element but reserves the space for it if the `Render`boolean is true.

Strings have 2 extension methods called `ShowElement()` and `HideElement(bool Render)` which calls the `Show()` and `Hide(Render)` methods for the element whose name equals to the string you called it on. If there's no such element, nothing will happen.

Every space in the `name` arguments of these classes will be converted underscores

## GuiButton

A clickable button

Not droppable

### Arguments

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| name | `string` | Name of the button control element (Can't be integer as string) | - |
| text | `string` | The text that appears on the button | - |
| ClickEvent | `Action` or `Action<string>` | The method that should be called when the button gets clicked. It can either be a method with no arguments or a method with a `string` argument that'll be the name of the button that called it. | - |
| height | `double?` | Height of the button | null |
| width | `double?` | Width of the button | null |
| rotation | `double?` | Rotation in degrees around the center of the button (Clockwise) | null |
| backgroundColor | `int[]` | The background color of the button in RGB (`new int[] { RValue, BValue, GValue }`) | null |
| textColor | `int[]` | The button's text color in RGB (`new int[] { RValue, BValue, GValue }`) | null |
| backgroundImage | `GuiBackgroundImage` | The background image of the button | null |

## GuiImage

An image

Droppable

### Arguments

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| sType | `ImageSource` | Indicates the source of the image for the `source` argument | - |
| source | `string` | Source of the image (URL or File depending on `imageType`) If it's from file it searches for the given path in `src/IMG` | - |
| height | `double?` | Height of the image | null |
| width | `double?` | Width of the image | null |

## GuiEmpty

A plain white element separator

Droppable

### Arguments

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| height | `double` | Height of the element | - |
| width | `double` | Width of the element | - |

## GuiText

A Text block

Droppable

### Arguments

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| text | `string` | The text that will appear | - | 
| fontSize | `double?` | The size of the text | null |
| textColor | `int[]` | The color of the text in RGB (`new int[] { RValue, BValue, GValue }`) | null |
| height | `double?` | Height of the textblock | null |
| width | `double?` | Width of the textblock | null |

## GuiTextBox

A box the user can write into.

Not droppable

### Arguments

### 1st option

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| watermark | `string` | A grey text that appears in the box when it has no value | - |
| changeAction | `Action<string>` | Gets called when the text in the box is changed. The `string` value is the new text. | - |
| text | `string` | The text that is in the box by default | "" |
| fontSize | `double?` | The font size of the box | null |
| backgroundColor | `int[]` | The background color of the box in RGB (`new int[] { RValue, BValue, GValue }`) | null |
| textColor | `int[]` | The color of the text that appears in the box in RGB (`new int[] { RValue, BValue, GValue }`) | null |
| height | `double?` | The height of the box | null |
| width  | `double?` | The width of the box | null |

### 2nd option

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| name | `string` | The name of the box | - |
| watermark | `string` | A grey text that appears in the box when it has no value | - |
| changeAction | `Action<string, string>` | Gets called when the text in the box is changed. The first parameter is the name of the box and the second parameter is the new text. | - |
| text | `string` | The text that is in the box by default | "" |
| fontSize | `double?` | The font size of the box | null |
| backgroundColor | `int[]` | The background color of the box in RGB (`new int[] { RValue, BValue, GValue }`) | null |
| textColor | `int[]` | The color of the text that appears in the box in RGB (`new int[] { RValue, BValue, GValue }`) | null |
| height | `double?` | The height of the box | null |
| width  | `double?` | The width of the box | null |

### Properties

| Property name | Type | Value |
| ------------- | ------------- | ------------- |
| Text | `string` | The text in the box |

## GuiDropdown

A dropdown menu

Not droppable (in itself)

### Arguments

### 1st option

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| Name | `string` | The name of the menu | - |
| defaultValue | `string` | Text value selected by default | - |
| Values | `string[]` | An array of text values able to be selected | - |
| changeAction | `Action<string, string>` | A method with 2 `string` arguments that'll be called when the selection changes and the new one is not the default selection. The first argument will be the name of the dropdown menu and the second one will be the selected value. | - |

### 2nd option

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| Name | `string` | The name of the menu | - |
| defaultValue | `GuiDroppableRow[]` | An array of droppable elements that will appear by default in a row as a selection | - |
| defaultValueName | `string` | The name of the default value | - |
| Values | `GuiDroppable[][]` | A two-dimensional array of droppable elements that will appear in the menu as separate rows each inner array. Each inner array has a type of `GuiDroppableRow[]` | - |` |
| valueNames | `string[]` | The name of each selection in `Values` (Should be the same length) | - |
| changeAction | `Action<string, string>` | A method with 2 `string` arguments that'll be called when the selection changes and the new one is not the default selection. The first argument will be the name of the dropdown menu and the second one will be the selected value (defined in `valueNames`). | - |

### Properties

| Property name | Type | Value |
| ------------- | ------------- | ------------- |
| Selected | `string` | (read only) The name of the selected item (The default value for the 2nd option is the name of the dropdown) |

### Methods

| Method name | Arguments | Description |
| ------------- | ------------- | ------------- |
| SetDefault | - | Sets the dropdown to its default value. |

## GuiCheckbox

A box you can put a tick in (a.k.a check it) or remove it

Not droppable

### Arguments

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| name | `string` | The name of the element | - |
| text | `string` | The text that appears next to the box | - |
| _checked | `bool` | If true the box will be checked by default, otherwise it won't | - |
| changeAction | `Action<bool>` or `Action<string, bool>` | Will be called when the box changes state. The `bool` value will be true if it's cheked and false if not. The `string` value will be the name of the checkbox. | - |
| height | `double?` | The height of the element | null |
| width | `double?` | The width of the element | null |
| textColor | `int[]` | The color of the text in RGB (`new int[] { RValue, BValue, GValue }`) | null |

### Properties

| Property name | Type | Value |
| ------------- | ------------- | ------------- |
| isChecked | `bool` | The state of the checkbox. True if selected, false if not. |

## GuiUpDown

A number-only textbox that has an up and a down arrow next to it modifying the value.

Not droppable

### Arguments
| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| name | `string` | The name of the element | - |
| changeAction | `Action<string, int>` or `Action<int>` | Gets called when the box changes value. The `string` value is the name of the element, the `int` value is the new value. | - |
| defaultValue | `int?` | The default value of the box | null |
| minimum | `int?` | The minimum value of the box | null |
| maximum | `int?` | The maximum value of the box | null |
| format | UpDownFormats | The formatting type of the box | UpDownFormats.General |
| increment | `int` | The value that gets added / subtracted from the box when one of the buttons is pressed | 1 |
| allowSpin | `bool` | If false, arrow buttons will be disabled | true |
| watermark | `string` | A grey text that appears in the box when it has no value | "" |
| height | `double?` | The height of the element | null |
| width | `double?` | The width of the element | null |

### Properties
| Property name | Type | Value |
| ------------- | ------------- | ------------- |
| Value | `int?` | The value that is in the box (null if nothing is present) |