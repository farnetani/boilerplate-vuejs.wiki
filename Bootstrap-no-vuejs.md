**Nota Importante**

Aqui você verá o passo a passo para se configurar o bootstrap no vuejs.

## Instalando algumas dependências antes: font-awesome Popper.js e jquery

### Font-Awesome

npm i -S font-awesome

Basta referenciar no arquivo main.js

```js
import 'font-awesome/css/font-awesome.css'
```

- Para testar o funcionamento, basta jogar em algum botão a tag:

```html
<i class="fa fa-github"></i>
```

Conforme o exemplo abaixo:

```html

 <button type="button" class="btn btn-secondary"><i class="fa fa-github"></i> 2</button>

```


### Instalando o jquery

npm i -S jquery

Precisamos referenciar no arquivo main.js

```js
window.$ = window.jQuery = require('jquery')
```

**Não podemos esquecer de referenciar no arquivo .eslintrc.js para ele não reclamar sobre o $ ou de jQuery transformando eles do tipo global para o eslint**

```js
  'rules': {
    // allow paren-less arrow functions
    'arrow-parens': 0,
    // allow async-await
    'generator-star-spacing': 0,
    // allow debugger during development
    'no-debugger': process.env.NODE_ENV === 'production' ? 2 : 0
  },
  // FARNETANI: esse conteúdo aqui
  globals: {
    $: true,
    jQuery: true
  }
```

### Popper.js

npm i -S popper.js

- Para configurar o popper.js precisamos fazer isso no webpack, mas especificamente no arquivo: **webpack.dev.conf.js** e colocar logo abaixo da linha que contém new FriendlyErrorsPlugin() e dentro de new webpack.Prov idePlugin({ ... }) o seguinte conteúdo: Popper: ['popper.js', 'default']

Ficando mais detalhadamente assim:

```js
    new FriendlyErrorsPlugin(),
    // *** FARNETANI: colocado para reconhecer o bootstrap ***
    new webpack.ProvidePlugin({
      $: 'jquery',
      jQuery: 'jquery',
      'window.jQuery': 'jquery',
      Popper: ['popper.js', 'default']
```

Também precisamos colocar essas referências no arquivo: webpack.prod.conf.js, logo abaixo de new webpack.DefinePlugin({...}), ficando assim:

```js
  plugins: [
    // http://vuejs.github.io/vue-loader/en/workflow/production.html
    new webpack.DefinePlugin({
      'process.env': env
    }),
    // *** FARNETANI: colocado para reconhecer o bootstrap ***
    new webpack.ProvidePlugin({
      $: 'jquery',
      jQuery: 'jquery',
      'window.jQuery': 'jquery',
      Popper: ['popper.js', 'default']
      // In case you imported plugins individually, you must also require them here:
      // Util: 'exports-loader?Util!bootstrap/js/dist/util',
      // Dropdown: 'exports-loader?Dropdown!bootstrap/js/dist/dropdown'
    }),

```

## Instalando o bootstrap

- npm i -S bootstrap@next

Use o @next para pegar sempre a última versão, que hoje é a @4.0.0-beta.2

Ir no arquivo main.js e referenciar/importar o bootstrap.min.css, ficando
o arquivo completo conforme abaixo:

```js
import Vue from 'vue'
import App from './App'
import router from './router'

import 'font-awesome/css/font-awesome.css'
import 'bootstrap/dist/css/bootstrap.min.css'

// Carrega o jquery
window.$ = window.jQuery = require('jquery')

// Carrega o javascript do bootstrap
require('bootstrap')

Vue.config.productionTip = false

/* eslint-disable no-new */
new Vue({
  el: '#app',
  router,
  template: '<App/>',
  components: { App }
})

```

## Testando a aplicação

- Para sabermos se está sendo tudo carregado: jquery + bootstrap basta colocar no componente HelloWorld.vue em template o seguinte código:

```html
<div class="btn-group" role="group" aria-label="Button group with nested dropdown">
  <button type="button" class="btn btn-secondary">1</button>
  <button type="button" class="btn btn-secondary"><i class="fa fa-github"></i> 2</button>

  <div class="btn-group" role="group">
    <button id="btnGroupDrop1" type="button" class="btn btn-secondary dropdown-toggle" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
      Dropdown
    </button>
    <div class="dropdown-menu" aria-labelledby="btnGroupDrop1">
      <a class="dropdown-item" href="#">Dropdown link</a>
      <a class="dropdown-item" href="#">Dropdown link</a>
    </div>
  </div>
</div>
```
