1.Normally in Vuejs, the data gets loaded in the client, that is not happening from the server which not good for SEO, because the crawler only looks the initial page, and our data gets loaded in frontend.
For better approach,
2.Fetch the data on the server and wait for it to be fetched before and then finished page is sent back to client.
For this we use special method in **page component** that nuxt will execute only in server ie. **asyncData**
```sh
asyncData() {
 return {
 }
}
```

It is as same as that **data** method
```sh
data() {
  return {
  }
}
```
**ayncData** is executed on the server and if we execute asynchronous task there like waiting for a timer or reaching out to backend to a server, then it will wait for this task to finish before it returns the page to the client.Hence, we will get a pre-rendered and complete page back to the client.

Use, data() for override data return from asyncData() because data() will execute only in client. so, it will override whatever is returned from asyncData().
```sh
data() {
  return {
  }
}
```

`this` keyword will not work in `asyncData()` because `asyncData()` runs before the component is created.