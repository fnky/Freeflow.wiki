### Document

A Freeflow document has the extension `.freeflow`. A document has a collection of nodes, styles used, etc.

### Revisioning

OS X Mavericks introduced a revision system for Document-based applications. Freeflow uses this system to keep track of versions for each document.

### Nodes

Nodes can have one or multiple parent nodes, one or multiple children of nodes or just be a single node by itself with no link.

### Artboards

Documents can feature multiple artboards.

### Linking

Nodes can be linked together for form a tree structure. These links determines the relation of nodes. Link paths can have labels as well.

### Styles

Styles defines the look of nodes. When a style is defined in a document, that style is available for all other nodes in that document. They can also be saved for later use. Properties of each style includes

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

Extend Freeflow's functionality with plugins and extend your toolbelt. Be able to manipulate documents and nodes to increase your productivity. It's easy for developers that are used to JavaScript to dive right into scripting for Freeflow.

[Read more about the JavaScript API here](//github.com/fnky/Freeflow/wiki/Plugin-API/)

## Actions / Tasks

Actions/Tasks makes it easy to combine a bulk of actions together in one task. This eases the procedure and takes less time to achieve your goal.

## Git Support

With support for git, version control makes it possible to keep track of changes and push to remote repositories.