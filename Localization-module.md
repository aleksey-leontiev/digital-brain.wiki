# Info
```js
info: {
  id:          "digitalBrain.core.localization",
  version:     "0.1",
  author:      "Alexey Leontiev",
  description: "It provides localization functionality."
}
```

# Config
```js
config: {
  locale: undefined
}
```

# API
```js
l10n: {
    locale: getLocale(),
    get: function(fileName) { return get(data.rootPath + fileName) }
}
```

# Example
```js
api.views.commitToPanel("assets/view.html", {
  t: api.l10n.get("assets/translation.json")
})
```

```html
<h1>{{t.title}}</h1>
```