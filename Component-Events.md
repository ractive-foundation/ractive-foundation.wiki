Dealing with Ractive events on components can be tricky, as Ractive doesn't treat component events as first class citizens. You can read up on Ractive Docs that will explain the scenario as well: http://docs.ractivejs.org/latest/components#-a-name-events-a-events

Here's a case study between two approaches to handling events.

**Scenario A: Utilizing proxy events as per RactiveJS component docs**

**Scenario B: Calling a function to emit semantic event**

####Usage
**Scenario A**
```html
<ux-anchor on-anchorclicked="semanticEvent" data="{ foo: 'bar' }">Click me</ux-anchor>
```
**Scenario B**
```html
<ux-anchor onclick="semanticEvent" data="{ foo: 'bar' }">Click me</ux-anchor>
```

***

####Internal implementation (ux-anchor.hbs)
**Scenario A**
```html
<a on-tap="anchorclicked">{{yield}}</a>
```
**Scenario B**
```html
<a on-tap="anchorClicked()">{{yield}}</a>
```


***


####Component JS (ux-anchor.js)
**Scenario A**
```javascript
Ractive.extend({
	template: Ractive.defaults.templates['ux-anchor'],
	isolated: true,
        oninit: function () {
            this.on('anchorClicked', function () {
                var args = [this.get('onclick')].concat(Array.prototype.slice.call(arguments));
                this.fire.apply(this, args);
                return false;
            });
        }
});
```
**Scenario B**
```javascript
Ractive.extend({
	template: Ractive.defaults.templates['ux-anchor'],
	isolated: true,
	anchorClicked: function () {
		this.fire(this.get('onclick'), this);
	}
});
```


***


####Listeners (from parent or other)
**Scenario A**
```javascript
ractive.on('semanticEvent', function (event) {
  // event: {
  //   context: { ... }, // { foo: 'bar' }
  //   original: { ... } // Original event
  //   node: { ... } // HTML node
  //   ...
  // }
});
```
**Scenario B**
```javascript

ractive.on('ux-anchor.semanticEvent', function (component) {
  // component: { ... } // .get() -> { foo: 'bar' }
});
```


***


The main advantages of **Scenario A** over **B** is working with events, rather than a component object. **A** provides much more data and gives the correct context of an action (an event) rather than just passing the component object itself.

TL;DR: Use **Scenario A**.