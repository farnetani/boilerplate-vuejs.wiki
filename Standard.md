# Padrão Standard

Pode ser utilizado tanto no ambiente frontend e backend.

## Instalação

npm i -D standard

Criar uma linha no script do package.json
"st": "standard --fix src/**/*.js src/**/*.ts",

## Executar

npm run st

## Exemplo

```
{
  "name": "graphql-node-api",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "build": "npm run st && npm run buildOnly && npm run stDist",
    "st": "standard --fix src/**/*.js src/**/*.ts",
    "stDist": "standard --fix dist/**/*.js",
    "buildOnly": "node_modules/.bin/tsc",
    "test": "standard --fix"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "eslint": "^4.10.0",
    "standard": "^10.0.3",
    "typescript": "2.5.3"
  }
}

```

