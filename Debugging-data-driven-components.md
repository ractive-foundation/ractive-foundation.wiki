## Passing/reformatting data from parent to child

For an example of reformatting data from parent -> child components:

* [ux-tabarea.hbs](https://github.com/themacclesoft/ractive-foundation/blob/master/src/components/ux-tabarea/ux-tabarea.hbs#L13)
* [ux-tabarea.js](https://github.com/themacclesoft/ractive-foundation/blob/master/src/components/ux-tabarea/ux-tabarea.js#L5)

## Debugging Example

```javascript
// Load "data" demo page, open up your browser console (or whatever your port is):
// http://localhost:9080/data.html

// This is our global object which contains all objects, instances, etc.
window.RactiveF;

// There are 2 regions on the page which are initialized as ractive containers, let's get the second one, which has all our data-driven demo components.
var widget = window.RactiveF.widgets[1];

// Find all immediate ancestors (children) of a certain component type.
widget.findAllChildComponents('ux-iconbar');

// Lets use the first ux-iconbar component on the page for a demo.
var dataDrivenIconBarComponent = widget.findAllChildComponents('ux-iconbar')[0];

// Or if you want to skip all the above, just do this:
var dataDrivenIconBarComponent = window.RactiveF.widgets[1].findAllChildComponents('ux-iconbar')[0];

// Here's the DOM element connected with this component. Hover to see it highlighted in browser.
dataDrivenIconBarComponent.el;

// What data does it have?
dataDrivenIconBarComponent.get();

// FIXME itemComponents is a problem here...
JSON.stringify(dataDrivenIconBarComponent.get(), null, 4);
Uncaught TypeError: Converting circular structure to JSON

// Lets create a copy of the data and work with that instead.
var newData = _.cloneDeep(dataDrivenIconBarComponent.get());
delete newData.itemComponents;
JSON.stringify(newData, null, 4);

{
  "class": "label-right",
  "items": [
    {
      "href": "/",
      "src": "images/fi-home.svg",
      "label": "Home"
    },
    {
      "href": "/path/to/blah",
      "src": "images/fi-bookmark.svg",
      "label": "Bookmark"
    },
    {
      "src": "images/fi-info.svg",
      "label": "Info",
      "class": "disabled"
    },
    {
      "src": "images/fi-mail.svg",
      "label": "Mail"
    },
    {
      "src": "images/fi-like.svg",
      "label": "Like"
    }
  ],
  "isDataModel": true
}

// Lets change the data, remove last 2 items
newData.items = _.dropRight(newData.items, 2);

// And export that here for re-use while testing.
JSON.stringify(newData, null, 4)

{
    "class": "label-right",
    "items": [
        {
            "href": "/",
            "src": "images/fi-home.svg",
            "label": "Home"
        },
        {
            "href": "/path/to/blah",
            "src": "images/fi-bookmark.svg",
            "label": "Bookmark"
        },
        {
            "src": "images/fi-info.svg",
            "label": "Info",
            "class": "disabled"
        }
    ],
    "isDataModel": true
}

// Now, lets set this new data into the component, and see it update immediately.
// Note that we don't use "datamodel" anymore, the component has already been initialised.
// Note we need to ensure isDataModel is true, I've left it here to be explicit, though it's not needed due to how "set()" API works.
dataDrivenIconBarComponent.set(newData);

// TL:DR - load http://localhost:9080/data.html and paste this into the console, to see the first ux-iconbar change:
window.RactiveF.widgets[1].findAllChildComponents('ux-iconbar')[0].set({
    "class": "label-right",
    "items": [
        {
            "href": "/",
            "src": "images/fi-home.svg",
            "label": "Home"
        },
        {
            "href": "/path/to/blah",
            "src": "images/fi-bookmark.svg",
            "label": "Bookmark"
        },
        {
            "src": "images/fi-info.svg",
            "label": "Info",
            "class": "disabled"
        }
    ],
    "isDataModel": true
});

// And to restore it:
window.RactiveF.widgets[1].findAllChildComponents('ux-iconbar')[0].set({
  "class": "label-right",
  "items": [
    {
      "href": "/",
      "src": "images/fi-home.svg",
      "label": "Home"
    },
    {
      "href": "/path/to/blah",
      "src": "images/fi-bookmark.svg",
      "label": "Bookmark"
    },
    {
      "src": "images/fi-info.svg",
      "label": "Info",
      "class": "disabled"
    },
    {
      "src": "images/fi-mail.svg",
      "label": "Mail"
    },
    {
      "src": "images/fi-like.svg",
      "label": "Like"
    }
  ],
  "isDataModel": true
});


// Finished!
```