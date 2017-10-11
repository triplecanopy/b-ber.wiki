
::: chapter:custom-js

## Custom JavaScript

### Remove Links from Pop-ups in iBooks

```js
if (document.documentElement.getAttribute('__ibooks_internal_theme')) {
  var fnlinks = document.querySelectorAll('.footnote-link')
  for (var i = 0; i < fnlinks.length; i++) {
    fnlinks[i].remove()
  }
}
```

### Normalize Link Behaviour on iBooks

```js
function clicked(e) {
  window.location.href = this.getAttribute('href')
  return false
}

var links = document.getElementsByTagName('a');
for (var i = 0; i < links.length; i++) {
  links[i].onclick = clicked
}
```

::: exit:custom-js
