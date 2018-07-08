`nuxt.config.js` file is used when we run `npm run dev`.

**mode**

1.mode: 'universal'

       we take advantages of nuxt pre rendering capabilities where it renders the vue views on server.

2.mode: 'spa'

       we take advantages of all the optimizing nuxt does but we don't use server side rerendering and get normal single page application

**head: {}**

1. Whatever is added in the head section is added to every single page.

**Changing the title of the page**

```sh
head: {
  title: 'Nuxt Blog'
}
```

2.Can add meta tags and links

3.Adding title in page component:

```sh
export default {
  name: "index",
  head: {
    title: 'A Blog Post'
  }
}
```

## Loading
customize the color of progress bar
```sh
loading: { color: '#3B8070', height: '4px', duration: 5000 }
```

adding loading indicator as circle

```sh
loadingIndicator: {
    name: 'circle',
    color: '#00d1b2'
  }
```

CSS property

can add true global css file

```sh
css: [
  '~assests/styles/main.css'
]
```


build property

can change the settings about the build process

```sh
build: {
    /*
    ** You can extend webpack config here
    */
}
```

dev property
dev settings takes boolean and define whether we are in development mode or not.

```sh
dev: true // are in development mode
```

```sh
 "scripts": {
    "dev": "nuxt",
    "build": "nuxt build",
    "start": "nuxt start",
    "generate": "nuxt generate",
    "lint": "eslint --ext .js,.vue --ignore-path .gitignore .",
    "precommit": "npm run lint"
  }
```

here build and start script in package.json file will always set to

```sh
dev: false
``` 

env property
 
this allows to set own environment variables the will be enjected in the project

```sh
env: {
  baseUrl: process.env.BASE_URL || 'https://blog-api.com'
}
```

to use it

```sh
process.env.baseURL
```

rootDir property

by default:

```sh
rootDir: '/'
```


```sh
rootDir: '/my-app/'
```
then all our app lives inside the my-app folder should include `/node_modules/` folder

router configs:

```sh
router: {
  base:''
}
```
can create routes like in vuejs
 we can also extend routes takes two params 
routes param is the nuxt routes created in pages folder
resolve param is to load a component on specified path
eg: following index.vue will always load if we don't set up in our pages folder

```sh
router: {
  extendRoutes(routes, resolve) {
    routes.push({
       path: '*',
       component: resolve(__dirname, 'pages/index.vue')
    })
  }
}
```

set default active class

```sh
router: {
   linkActiveClass: 'active'
}
```

attach active css class to any active link.

```sh
srcDir: 'client-app/'
```


