Here you can find each of the current GUI classes listed with their arguments

If an argument has a default value that means it's optional

For arguments that have a default value of null, it means that that property of the gui element will have its default value

The arguments are in giving order in the table

# Argument objects
| Name | Type | Descrtiption |
| ------------- | ------------- | ------------- |
| ImageSource | `enum` | Indicates what kind of source you use (`URL` of `File`) |
| GuiBackgroundImage | `class` | Background image for usable classes that uses it <br> <table> <thead> <tr> <th>Argument name</th> <th>Type</th><th>Description</th></thead> </tr> <tr> <th>imageType</th><th>`ImageSource`</th><th>Indicates the source of the image for the `source` argument</th></tr> <tr><th>source</th><th>`string`</th><th>Source of the image (URL or File depending on `imageType`) If it's from file it searches for the given path in `src/IMG`</th></tr></table> |

# Usable classes as creator elements
## GuiButton

A clickable button

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| name | `string` | Name of the button control element (Can't be integer as string) | - |
| text | `string` | The text that appears on the button | - |
| ClickEvent | `Action` or `Action<string>` | The method that should be called when the button gets clicked. It can either be a `void` with no arguments or a `void` with a `string` argument that will be the name of the button that called the method. | - |
| height | `double?` | Height of the button | null |
| width | `double?` | Width of the button | null |
| backgroundColor | `int[]` | The background color of the button in RGB (`new int[] { RValue, BValue, GValue }`) | null |
| backgroundImage | `GuiBackgroundImage` | The background image of the button | null |

## GuiImage

An image

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| sType | `ImageSource` | Indicates the source of the image for the `source` argument | - |
| source | `string` | Source of the image (URL or File depending on `imageType`) If it's from file it searches for the given path in `src/IMG` | - |
| height | `double?` | Height of the image | null |
| width | `double?` | Width of the image | null |

## GuiEmpty

A plain white image

| Argument | Type | Description | Default value |
| ------------- | ------------- | ------------- | ------------- |
| height | `double` | Height of the element | - |
| width | `double` | Width of the element | - |