# Localization Module
It provides functionality for translation into other languages.

# Configuration
| Name   | Default Value | Description                                   |
|--------|---------------|-----------------------------------------------|
| locale | undefined     | provides locale value for example: ru, en, gb |

# API
| Name               | Description                                  |
|--------------------|----------------------------------------------|
| l10n.locale        | returns current locale                       |
| l10n.get(fileName) | returns hash of strings for specified locale |

# Example
module.js
```js
function init(api) {
  api.views.commitToPanel("assets/view.html", {
    t: api.l10n.get("assets/translation.json")
  })
}
```

assets/view.html
```html
<h1>{{t.title}}</h1>
```

assets/translation.json
```js
{
  "ru": { "title": "Заголовок" },
  "en": { "title": "Title" }
}
```