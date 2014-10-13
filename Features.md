### Document

A Freeflow document has the extension `.freeflow`. The document describes everything from objects and their respective styles.

### Revisioning (native)

OS X Mavericks introduced a revision system for Document-based applications. Freeflow uses this system to keep track of versions for each document.

### Objects

Objects are the individual items in a document. Object can have one parent, multiple children of objects or just a single object by itself with no relation.

### Linking

Each object can be linked together for form a tree structure. These links determines the relation of objects. Link paths can have labels as well.

### Styles

Styles defines the look of objects. When a style is defined in a document, that style is available for all other objects in that document. They can also be saved for later use. Properties of each style includes

- Border — Size, Width, Style
- Background – Color, Gradient, Image
- Shadow – Color, Offset, Blur, Spread
- Inner Shadow – Color, Offset, Blur, Spread
- Reflection – Strength, Distance
- Radius
- Padding
- Link Color (Path between objects)
- Opacity
- Font – Face, Weight, Size, Style, Color, Shadow, Alignment, Spacing

Styles uses the same properties available in SVG for easy exporting.

### Exporting

Documents can be exported to a range of formats

- SVG
- PDF
- PNG
- HTML & CSS
- EPS
- JPEG
- TIFF

## Plug-Ins

Extend Freeflow's functionality with plugins and extend your toolbelt. Be able to manipulate documents to increase your productivity. It's easy for developers that are used to JavaScript to dive right into scripting for Freeflow.

[Read more about the JavaScript API here](//github.com/fnky/Freeflow/wiki/Plugin-API/)

## Actions / Tasks

Actions/Tasks makes it easy to combine a bulk of actions together in one task. This eases the procedure and takes less time to achieve your goal.

To be continued...