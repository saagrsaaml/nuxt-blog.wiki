Just like `asyncData()` , it is a special method added by `nuxt`.

Just like `asyncData()` , it runs either on the server for the first load or on the clients. It behaves exactly like `asyncData()` and even it gets same `context` object and we have return a `promise` here.

```sh
fetch(context) {
    return new Promise((resolve, reject) => {
      setTimeout(() => {
        resolve({
          loadedPosts: [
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
        })
      }, 1500)
    }).then(data => {
      **context.store.commit('setPosts', data.loadedPosts)**
    }).catch(e => {
      context.error(e)
    })
```