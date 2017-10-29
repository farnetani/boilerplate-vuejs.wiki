# SUPER DICA FARNETANI : Eslint

Dica para vocês não sofrerem com vários editores como é o meu caso que uso (Sublime, Vscode, ATOM)...não
me apego a nenhum, mas meu predileto é o sublime (rs) por ser mais clean e mais leve. Trabalho com 4 telas e
com várias instâncias dele abertas e é o mais estável de todos (apesar de dar uma travada no windows de vez em
quando...rs)

## Precisamos antes de mais nada ter o eslint instalado:
npm i -g eslint

Em aplicações criados pelo vue-cli normalmente já vem no package.json e para você verificar se está instalado é só usar o atalho em:

node_modules\.bin\eslint --version

Mas prefiro usar ele globalmente e para isso você deve instalar as seguintes dependências:

```
npm i -g eslint-config-standard
npm i -g eslint-plugin-import
npm i -g eslint-plugin-standard
npm i -g eslint-plugin-node@latest 
npm i -g eslint-plugin-promise 
```
Ou se preferir (eu prefiro...rs), rode todos numa linha só:

```
npm i -g eslint-config-standard eslint-plugin-import eslint-plugin-standard eslint-plugin-node@latest  eslint-plugin-promise 

```

Agora é o seguinte, em algumas situações pode ser que o eslint não encontre o padrão standard (um dos mais utilizados), aí o macete é configurar ele através do comando e da escolha das opções abaixo:

** Faça uma cópia do arquivo .eslintrc.js antes porque esse cara sobrescreverá ele caso exista!**

```
eslint --init

Responda com as opções:

 > Use a popular style guide
 > Standard
 > JavaScript
```
Será criado o arquivo **.eslintrc.js**

```
module.exports = {
  'extends': 'standard'
}
```


- Feito tudo isso, você poderá executar esse comando (FODÁSTICO) manualmente:

```
eslint --fix . --ext .js, .vue src
```

Destaque para o --fix que irá corrigir tudo maravilhosamente bem para você (UFA!). O ponto final depois do --fix 
é facultativo e se refere ao local aonde você quer rodar o trem!

Para automatizar, basta adicionar um script no package.json para sempre rodar isso através do comando:

```
npm run eslint
```

Criar a linha no package.json na seção scripts:

```
"eslint": "eslint --fix --ext .js,.vue src test/unit/specs test/e2e/specs"
```
Ou editar a que já existe com lint e adicionar a palavra --fix antes de --ext e já era!

No sublime eu utilizo um cara chamado Prettify Code que já me ajuda a formatar o código, recomendo a todos!

Segue um exemplo abaixo de um caso prático:

```
λ npm run lint

> @coreui/vue@1.0.3 lint C:\Web\Producao\Farsoft\CoreUI\CoreUI-Vue\Vue_Starter
> eslint --ext .js,.vue src test/unit/specs test/e2e/specs

C:\Web\Producao\Farsoft\CoreUI\CoreUI-Vue\Vue_Starter\src\views\pages\Login.vue
  11:1   error  Expected indentation of 2 spaces but found 4  indent
  12:1   error  Expected indentation of 4 spaces but found 6  indent
  12:12  error  Missing space before function parentheses     space-before-function-paren
  13:1   error  Expected indentation of 6 spaces but found 8  indent
  14:1   error  Expected indentation of 4 spaces but found 6  indent
  15:1   error  Expected indentation of 2 spaces but found 4  indent

✖ 6 problems (6 errors, 0 warnings)
  6 errors, 0 warnings potentially fixable with the `--fix` option.

npm ERR! code ELIFECYCLE
npm ERR! errno 1
npm ERR! @coreui/vue@1.0.3 lint: `eslint --ext .js,.vue src test/unit/specs test/e2e/specs`
npm ERR! Exit status 1
npm ERR!
npm ERR! Failed at the @coreui/vue@1.0.3 lint script. npm ERR! This is probably not a problem with npm. There is likely additional logging output above.

npm ERR! A complete log of this run can be found in:
npm ERR!     C:\Users\farnetani\AppData\Roaming\npm-cache\_logs\2017-10-23T15_35_59_391Z-debug.log

C:\Web\Producao\Farsoft\CoreUI\CoreUI-Vue\Vue_Starter (master)
λ npm run eslint

> @coreui/vue@1.0.3 eslint C:\Web\Producao\Farsoft\CoreUI\CoreUI-Vue\Vue_Starter
> eslint --fix --ext .js,.vue src test/unit/specs test/e2e/specs
```

Outro link
<https://standardjs.com/readme-esla.html>

```
Usando Package Control, instale SublimeLinter y SublimeLinter-contrib-standard.

Para formateo automático al guardar, instale StandardFormat.
```

Att.,

Arlei Ferreira Farnetani Junior