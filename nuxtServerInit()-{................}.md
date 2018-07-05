Special method in vuex store which will be executed one time only on the server.
action that will be automatically dispatched by Vuex.
```sh
actions: {
  nuxtServerInit(vuexConext, context) { // context payload is same context we get in a`syncData()` and `fetch()`
    // initialise our store
  }
}
```

eg:
```sh
nuxtServerInit(vuexContext, context) {
        return new Promise((resolve, reject) => {
          setTimeout(() => {
            vuexContext.commit('setPosts', [
                {
                  id: '1',
                  thumbnail: "https://thumbs.dreamstime.com/b/woman-wearing-yellow-floral-top-116695890.jpg",
                  title: "Old People Work Hard",
                  previewText: "At least I believe they do"
                },
                {
                  id: '2',
                  thumbnail: "https://thumbs.dreamstime.com/b/green-white-red-abstract-painting-116695780.jpg",
                  title: "Crawling Over Sand",
                  previewText: "ricks to crawl correctly!"
                },
                {
                  id: '3',
                  thumbnail: "https://thumbs.dreamstime.com/b/woman-wearing-yellow-floral-top-116695890.jpg",
                  title: "Apples Are Real",
                  previewText: "Apples are born from apples"
                }
              ]
            )
            resolve()
          }, 1500)
        })
      }
````

requires nuxtServerInt() to return new Promise