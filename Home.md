### Via data attributes
Activate a modal without writing JavaScript. Set `data-toggle="bs.modal"` on a controller element, like a button
```html
<button type="button" data-toggle="bs.modal">Launch modal</button>
```

### Options
Name | Type | Default | Description
--- | --- | --- | ---
id | string | |

### Options from Bootstrap
Name | Type | Default | Description
--- | --- | --- | ---
backdrop | boolean or the string 'static' | true | Includes a modal-backdrop element. Alternatively, specify static for a backdrop which doesn't close the modal on click.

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
#### .showSpinner()
#### .hideSpinner()
#### .show()
#### .hide()
#### .element()
#### .clearNotification()
#### .setNotification()
#### .prependToBody()
#### .hideBody()
#### .setBody()
#### .setTitle()
#### .setFooter()

### Events
