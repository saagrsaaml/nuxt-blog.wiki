in `nuxt.config.js`

```sh
const bodyParser = require('body-parser')

serverMiddleware: [
    bodyParser.json(),
    '~/api'
  ]
```

different from other middlewarebe 
serverMiddleware is a collection of node and express compactible middlewares that will be executed prior to nuxt rendering process. here we can register any express middleware that we want to run first including our own one.

create a new folder `api/`
create a `index.js`  inside `api/`

install express

`yarn add express`

`api/index.js`

```sh
const express = require('express')

const router = express.Router()

const app = express()

router.use((req, res, next) => {
  Object.setPrototypeOf(req, app.request)
  Object.setPrototypeOf(res, app.response)
  req.res = res
  res.req = req
  next()
})

router.post('/track-data', (req, res) => {
  console.log('Stored data !', req.body.data);
  res.status(200).json({message: 'Success!'});
});

module.exports = {
  path: '/api',
  handler: router
}

```
install body-parser

`yarn add body-parser`

to test the middleware use in the `store/index.js` inside `store/`
```sh
authenticateUser(vuexContext, authData) {
        let authUrl = 'https://www.googleapis.com/identitytoolkit/v3/relyingparty/verifyPassword?key='+ process.env.fbAPIKey
        if(!authData.isLogin){
          authUrl = 'https://www.googleapis.com/identitytoolkit/v3/relyingparty/signupNewUser?key=' + process.env.fbAPIKey
        }
        return this.$axios.$post(authUrl,{
          email: authData.email,
          password: authData.password,
          returnSecureToken: true
        }).then(result => {
          vuexContext.commit('setToken', result.idToken)
          localStorage.setItem('token', result.idToken)
          localStorage.setItem('tokenExpiration', new Date().getTime() + Number.parseInt(result.expiresIn * 1000))
          Cookie.set('jwt', result.idToken)
          Cookie.set('expirationDate',  new Date().getTime() + +result.expiresIn * 1000 )

          return this.$axios.$post('http://localhost:3000/api/track-data',{data: 'Authenticated'})

        }).catch(e => console.error(e))
      },
```

prints 'Stored data !' Authenticated'