Freeflow allows your to extend its functionality using scripts. These scripts are written in JavaScript, so theres no need to learn a new language if you already have some experience with it.

~~Since Freeflow Plug-Ins run on Node, mostly all modules from NPM are available.~~

## Document Manipulation

With the notion of DOM manipulation and a well-known jQuery-inspired API for selecting and manipulating documents and objects, it is trivial to make powerful plugins.

- Tag-like selectors (e.g. `object`) selects types of objects.
- ID-like selectors (`#`) selects the IDs of objects.
- ~~Class-like selectors (`.`) selects the group of objects.~~
- Attribute-selectors (`[name*="my title"]`) selects objects that meets the condition of the selector.

```javascript
// Remove all objects of type object
$('object').remove();

// Set text 'Hello World' for object with ID 0
$('#0').text('Hello World');

// Returns array with names of all objects which name starts with 'layer-'
var layers = $('object[name*="layer-"]').get('name');
```

## Utilities

There's also a range of utility functions available for easing the development. We use [Lodash](https://lodash.com/) as our primary utility belt.