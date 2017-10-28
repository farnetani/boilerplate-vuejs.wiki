# Criando um esquema de notificação de erro TOP

- Exemplo visual do notify que implementei:

![Exemplo do notify em funcionamento...](https://imgur.com/GMH614a)

- Crie uma pasta: plugins ou utils, enfim, como você preferir:
- Crie um arquivo notify.js com o conteúdo abaixo:

```
export class Notify {
  error (message, timeout = 2000, title = 'Atenção: ') {
    if (!process.browser) return () => {}
    return require('izitoast')['error']({
      title,
      message,
      timeout,
      position: 'topCenter'
    })
  }
}
```

- Instale o izitoast
npm i --save izitoast

- Referencie ele no main.js

```
import 'izitoast/dist/css/iziToast.min.css'
import 'izitoast/dist/js/iziToast.min.js'
```

Agora para usá-lo no seu projeto em qualquer lugar,
basta fazer assim:
```
import { Notify } from '@/plugins/notify.js'

const msg = new Notify()


// Para usar:
msg.error('mensagem de erro que deseja passar!', 5000)

```

## Exemplo de uma aplicação real no http.js

```
import axios from 'axios'
import { Notify } from '@/plugins/notify.js'

const msg = new Notify()

// import localforage from 'localforage'

const http = axios.create({
  baseURL: process.env.API_URL
})

const intercepRequest = async (config) => {
  // const token = await localforage.getItem('token')

  // if (token) {
  //   config.headers.common['x-access-token'] = token
  // }

  // Passa a x-app do aplicativo
  config.headers.common['x-app'] = process.env.X_APP
  config.headers.common['Content-Type'] = 'application/json'

  return config
}

const intercepRequestError = (error) => {
  console.log('erro')
  Promise.reject(error)
}

const intercepResponse = (response) => response

const intercepResponseError = (error) => {
  tratarErro(error.response)

  Promise.reject(error)
}

const tratarErro = (e) => {
  if (e === undefined) {
    console.log('Erro, servidor fora do ar!')
    msg.error('Servidor fora do ar!')
  } else {
    let _msg = e.status + ' : ' + e.statusText
    console.log(_msg)

    if (e.status === 404) {
      _msg = 'Usuário ou senha inválidos!!!'
      msg.error(_msg, 5000)
    }
  }
}

http.interceptors.request.use(intercepRequest, intercepRequestError)
http.interceptors.response.use(intercepResponse, intercepResponseError)

export default http

```

Naturalmente fica a tarefa de criar o success, info, etc...seguindo por analogia o que fiz com o error.

**Se gostou da dica, dá um like na estrelinha do projeto!**

Mais uma SUPER DICA FARNETANI para vocês!

Arlei F. Farnetani Junior