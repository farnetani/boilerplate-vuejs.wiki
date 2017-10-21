**Nota Importante**

Aqui demonstro como gerar um projeto através do vue-cli.

## Vue-cli

- Site oficial: https://github.com/vuejs/vue-cli
- Instalação

```
npm i -g vue-cli
```

- Para ver a versão instalada

```
vue --version

```

- Para ver a lista de comandos

```
vue --help ou apenas vue
```
- Output da tela:

```
Commands:

    init        generate a new project from a template
    list        list available official templates
    build       prototype a new project
    help [cmd]  display help for [cmd]
```

## Então para criar um novo projeto

- Temos a opção de se criar 6 modelos de projetos:

	- webpack: o mais completo e mais recomendado deles
	- webpack-simple: um modelo mais simples, mas também com webpack
	- browserify
	- broserify-simple
	- pwa: recomendado para PWA aplicações
	- simple: o mais simples de todos


### Criando os 6 modelos diferentes

```
cd\web
mkdir aprendendo-vuejs
cd\aprendendo-vuejs
```

- webpack

```
$ vue init webpack webpack

? Project name webpack
? Project description A Vue.js project
? Author Arlei Ferreira Farnetani Junior <farnetani@gmail.com>
? Vue build standalone
? Install vue-router? Yes
? Use ESLint to lint your code? Yes
? Pick an ESLint preset Standard
? Setup unit tests with Karma + Mocha? Yes
? Setup e2e tests with Nightwatch? Yes

   vue-cli · Generated "webpack".

   To get started:

     cd webpack
     npm install
     npm run dev

   Documentation can be found at https://vuejs-templates.github.io/webpack
```

- webpack-simple:

```
$ vue init webpack-simple webpack-simple

? Project name webpack-simple
? Project description A Vue.js project
? Author Arlei Ferreira Farnetani Junior <farnetani@gmail.com>
? Use sass? Yes

   vue-cli · Generated "webpack-simple".

   To get started:

     cd webpack-simple
     npm install
     npm run dev.
```

- browserify:

```
$ vue init browserify browserify

? Project name browserify
? The version of the package 0.1.0
? Project description A Vue.js project
? Author Arlei Ferreira Farnetani Junior <farnetani@gmail.com>
? Vue build standalone
? Use ESLint to lint your code? Yes
? Setup unit tests with Karma + Jasmine? Yes

   vue-cli · Generated "browserify".

   To get started:

     cd browserify
     npm install
     npm run dev

	```

- broserify-simple:

```
$ vue init browserify-simple browserify-simple

? Project name browserify-simple
? Project description A Vue.js project
? Author Arlei Ferreira Farnetani Junior <farnetani@gmail.com>

   vue-cli · Generated "browserify-simple".

   To get started:

     cd browserify-simple
     npm install
     npm run dev

```

- pwa

```
$ vue init pwa pwa

? Project name pwa
? Project short name: fewer than 12 characters to not be truncated on homescreens (default: same as name)
? Project description A Vue.js project
? Author Arlei Ferreira Farnetani Junior <farnetani@gmail.com>
? Vue build standalone
? Install vue-router? Yes
? Use ESLint to lint your code? Yes
? Pick an ESLint preset Standard
? Setup unit tests with Karma + Mocha? Yes
? Setup e2e tests with Nightwatch? Yes

   vue-cli · Generated "pwa".

   To get started:

     cd pwa
     npm install
     npm run dev

   Documentation can be found at https://vuejs-templates.github.io/webpack

```

- simple

```
$ vue init simple simple

? name simple
? author Arlei Ferreira Farnetani Junior <farnetani@gmail.com>

   vue-cli · Generated "simple".
```

