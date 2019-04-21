## File structure

```bash
$ tree app/assets/
app/assets/
├── config
│   └── manifest.js
├── images
└── stylesheets
    ├── application.scss   # global scss
    └── shared             # scss shared with webpacker
        └── variables.scss


$ tree app/javascript -I node_modules -L 3
app/javascript
├── channels               # action cable
│   ├── consumer.js
│   └── index.js
├── components             # react components
│   ├── ReactApp
│   │   ├── About.jsx
│   │   ├── Contact.jsx
│   │   ├── Home.jsx
│   │   ├── NoMatch.jsx
│   │   ├── TopNav.jsx
│   │   └── TopNav.module.scss  # component-specific scss
│   └── ReactApp.js
├── packs                       # entry points for webpack
│   ├── application.js
│   └── server_rendering.js
└── src                         # custom javascript imported into application.js
    └── index.js
```