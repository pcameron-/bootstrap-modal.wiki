### Contents
- [Options](#options)
- [Global Methods](#global-methods)
- [Methods](#methods)
- [Events](#events)

### Via data attributes
Activate a modal without writing JavaScript. Set `data-toggle="bs.modal"` on an element, like a button. It will open and show the modal on the `click` event.
```html
<button type="button" data-toggle="bs.modal">Launch modal</button>
```
### Via JavaScript
```javascript
$.bootstrap.modal(options);
```

### Options
Name | Type | Default | Description
--- | --- | --- | ---
id | string | |
title | string | |
body | string | |
footer | string | |
size | string | |
url | string | |
ajax.type | string | get |
ajax.cache | boolean | false |
data | object | |
closeButton.showOnHeader | boolean | true |
closeButton.showOnFooter | boolean | true |
templates.modal | string | ```<div class="modal fade" tabindex="-1" role="dialog"><div class="modal-dialog"><div class="modal-content"><div class="modal-body"></div><div class="modal-footer"></div></div></div></div>``` |
templates.header | string | ```<div class="modal-header"><h4 class="modal-title"></h4></div>``` |
templates.clearfix | string | ```<div class="clearfix"></div>``` |
templates.ajaxErrorMessage | string | ```<div class="alert alert-danger">{0}</div>``` | Message that is shown if the ajax method on the `refresh()` method fails, or there is no data returned. `{0}` is replaced with the error string.

### Options from Bootstrap
Name | Type | Default | Description
--- | --- | --- | ---
backdrop | boolean or the string 'static' | true | Includes a modal-backdrop element. Alternatively, specify static for a backdrop which doesn't close the modal on click.
keyboard | boolean | true | Closes the modal when escape key is pressed.
show | boolean | true | Shows the modal when initialized.

### Global Methods
#### $.bootstrap.modal(options)
```javascript
$.bootstrap.modal({
  title: 'Hello',
  body: 'World!'
});
```
#### $.bootstrap.modal.configureDefaults(options)
#### $.bootstrap.modal.find(selector)
#### $.bootstrap.modal.alert(message, callback)
```javascript
$.bootstrap.modal.alert('Alert! Something happened!', function () {
  console.log('This fires after the alert is closed.');
});
```
#### $.bootstrap.modal.alert(options, callback)
#### $.bootstrap.modal.confirm(message, callback)
#### $.bootstrap.modal.confirm(options, callback)

### Methods
#### .refresh()
```javascript
```
#### .showSpinner()
```javascript
```
#### .hideSpinner()
```javascript
```
#### .show()
#### .hide()
#### .element()
```javascript
var jQueryObject = $.bootstrap.modal({...}).element();
```
#### .clearNotification()
```javascript
```
#### .setNotification(content)
```javascript
```
#### .prependToBody(content)
```javascript
```
#### .hideBody()
```javascript
```
#### .setBody(content)
```javascript
$.bootstrap.modal({ body: 'Default body' }).setBody('Replacing body');
```
#### .setTitle(content)
```javascript
$.bootstrap.modal({ title: 'Default title' }).setTitle('Replacing title');
```
#### .setFooter(content)
```javascript
```

### Events
Type | Description
--- | ---
completed.ajax.bs.modal | This fires when the `refresh()` method finishes its ajax call whether it succeeded or failed.
failed.ajax.bs.modal | This fires when the `refresh()` method finishes its ajax call and **failed**.
success.ajax.bs.modal | This fires when the `refresh()` method finishes its ajax call and **succeeded**.