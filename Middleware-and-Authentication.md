Middleware: 
Middleware describes a function that is executed before a route is loaded.
we can attach middleware to all our routes or per layout or per page basis.

inside `middleware/`
create `log.js`

is a function which receives a context object
and inside this function we can run whichever code we want to run and will be executed before given page is loaded.

if we are running asynchronous code here then we have to return a promise

eg

```sh
export default function (context) {
   return axios.get()
}
```

if we are running synchronous code here then we don't need to return anything

eg

```sh
export default function (context) {
   
}
```

this funtion(){}, both runs in client and a server.
in a server for first load.

we need to attach it to a page to run the middleware.

It only works in page component.

the middleware is executed when a page component using that middleware is loaded

```sh
<script>

export default {
  name: "index",
  middleware: 'log',
  computed: {
    loadedPosts() {
      return this.$store.getters.loadedPosts
    }
  }
}
</script>
```

in the same way we can add middleware in layouts and components

middleware is executed in multiple levels.

lastly to add to in all routes

```sh
router: {
  middleware: 'log'
}
```
in` nuxt.config.js file`
