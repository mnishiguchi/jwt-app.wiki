## File structure

```bash
$ tree app/assets/
app/assets/
├── config
│   └── manifest.js
├── images
└── stylesheets            # global styles
    └── application.scss
```

```bash
$ tree app/javascript -I node_modules -L 3
app/javascript
├── channels               # for action cable
│   ├── consumer.js
│   └── index.js
├── components             # react components
│   ├── ReactApp
│   │   ├── About.jsx
│   │   ├── Contact.jsx
│   │   ├── Home.jsx
│   │   ├── NoMatch.jsx
│   │   └── TopNav.jsx
│   └── ReactApp.js
├── js                     # custom javascript
│   └── index.js
└── packs                  # entry points for webpack
    ├── application.js
    └── server_rendering.js
```