
<p class="tip">**Nota Importante**

Aqui demonstrarei como fica a estrutura de cada tipo de projeto gerado pelo vue-cli para efeito de curiosidade.

</p>

# webpack

```
webpack/
├─┬ build/
│ ├── build.js
│ ├── check-versions.js
│ ├── dev-client.js
│ ├── dev-server.js
│ ├── utils.js
│ ├── vue-loader.conf.js
│ ├── webpack.base.conf.js
│ ├── webpack.dev.conf.js
│ ├── webpack.prod.conf.js
│ └── webpack.test.conf.js
├─┬ config/
│ ├── dev.env.js
│ ├── index.js
│ ├── prod.env.js
│ └── test.env.js
├─┬ scripts/
│ └── generate-docs.js
├─┬ src/
│ ├─┬ assets/
│ │ └── logo.png
│ ├─┬ components/
│ │ └── HelloWorld.vue
│ ├─┬ router/
│ │ └── index.js
│ ├── App.vue
│ └── main.js
├── static/
├─┬ test/
│ ├─┬ e2e/
│ │ ├─┬ custom-assertions/
│ │ │ └── elementCount.js
│ │ ├─┬ specs/
│ │ │ └── test.js
│ │ ├── nightwatch.conf.js
│ │ └── runner.js
│ └─┬ unit/
│   ├─┬ specs/
│   │ └── Hello.spec.js
│   ├── .eslintrc
│   ├── index.js
│   └── karma.conf.js
├── .babelrc
├── .editorconfig
├── .eslintignore
├── .eslintrc.js
├── .postcssrc.js
├── index.html
├── package-lock.json
├── package.json
└── README.md

```

# webpack-simple

```
webpack-simple/
├─┬ src/
│ ├─┬ assets/
│ │ └── logo.png
│ ├── App.vue
│ └── main.js
├── .babelrc
├── index.html
├── package-lock.json
├── package.json
├── README.md
└── webpack.config.js
```


# browserify

```
browserify/
├─┬ dist/
│ └── build.css
├─┬ src/
│ ├─┬ components/
│ │ └── Hello.vue
│ ├── App.vue
│ └── main.js
├─┬ test/
│ └─┬ unit/
│   └── Hello.spec.js
├── .babelrc
├── .eslintrc
├── index.html
├── karma.conf.js
├── package-lock.json
├── package.json
└── README.md
```

# browserify-simple

```
browserify-simple/
├── dist/
├─┬ src/
│ ├── App.vue
│ └── main.js
├── .babelrc
├── doc-directory-create.js
├── doc-directory-tree.js
├── index.html
├── package-lock.json
├── package.json
└── README.md
```

# pwa

```
pwa/
├─┬ build/
│ ├── build.js
│ ├── check-versions.js
│ ├── dev-client.js
│ ├── dev-server.js
│ ├── load-minified.js
│ ├── service-worker-dev.js
│ ├── service-worker-prod.js
│ ├── utils.js
│ ├── vue-loader.conf.js
│ ├── webpack.base.conf.js
│ ├── webpack.dev.conf.js
│ ├── webpack.prod.conf.js
│ └── webpack.test.conf.js
├─┬ config/
│ ├── dev.env.js
│ ├── index.js
│ ├── prod.env.js
│ └── test.env.js
├─┬ src/
│ ├─┬ assets/
│ │ └── logo.png
│ ├─┬ components/
│ │ └── Hello.vue
│ ├─┬ router/
│ │ └── index.js
│ ├── App.vue
│ └── main.js
├─┬ static/
│ ├─┬ img/
│ │ └─┬ icons/
│ │   ├── android-chrome-192x192.png
│ │   ├── android-chrome-512x512.png
│ │   ├── apple-touch-icon-120x120.png
│ │   ├── apple-touch-icon-152x152.png
│ │   ├── apple-touch-icon-180x180.png
│ │   ├── apple-touch-icon-60x60.png
│ │   ├── apple-touch-icon-76x76.png
│ │   ├── apple-touch-icon.png
│ │   ├── favicon-16x16.png
│ │   ├── favicon-32x32.png
│ │   ├── favicon.ico
│ │   ├── msapplication-icon-144x144.png
│ │   ├── mstile-150x150.png
│ │   └── safari-pinned-tab.svg
│ └── manifest.json
├─┬ test/
│ ├─┬ e2e/
│ │ ├─┬ custom-assertions/
│ │ │ └── elementCount.js
│ │ ├─┬ specs/
│ │ │ └── test.js
│ │ ├── nightwatch.conf.js
│ │ └── runner.js
│ └─┬ unit/
│   ├─┬ specs/
│   │ └── Hello.spec.js
│   ├── .eslintrc
│   ├── index.js
│   └── karma.conf.js
├── .babelrc
├── .editorconfig
├── .eslintignore
├── .eslintrc.js
├── .postcssrc.js
├── doc-directory-create.js
├── doc-directory-tree.js
├── index.html
├── package-lock.json
├── package.json
└── README.md
```

# simple

Apenas o arquivo index.html

```html
<!DOCTYPE html>
<html>
<head>
  <title>Welcome to Vue</title>
  <script src="https://unpkg.com/vue"></script>
</head>
<body>
  <div id="app">
    <img src="https://vuejs.org/images/logo.png" alt="Vue logo">
    <h1>{{ greeting }}</h1>
    <ul>
      <li>
        To learn more about Vue, visit
        <a :href="docsURL" target="_blank">
          {{ humanizeURL(docsURL) }}
        </a>
      </li>
      <li>
        For live help with simple questions, check out
        <a :href="gitterURL" target="_blank">
          the Gitter chat
        </a>
      </li>
      <li>
        For more complex questions, post to
        <a :href="forumURL" target="_blank">
          the forum
        </a>
      </li>
    </ul>
  </div>

  <script>
    new Vue({
      el: '#app',
      data: {
        greeting: 'Welcome to your Vue.js app!',
        docsURL: 'http://vuejs.org/guide/',
        gitterURL: 'https://gitter.im/vuejs/vue',
        forumURL: 'http://forum.vuejs.org/'
      },
      methods: {
        humanizeURL: function (url) {
          return url
            .replace(/^https?:\/\//, '')
            .replace(/\/$/, '')
        }
      }
    })
  </script>
</body>
</html>
```
