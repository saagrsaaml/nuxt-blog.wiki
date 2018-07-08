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

use srcDir to store all our components folder inside subfolder of client-app excluding `node_modules/` folder
```sh
srcDir: 'client-app/'
```

transition property:
used for setting page transition during route changing

```sh
transition: 'css-class-name'
```
or

```sh
transition: {
  name: 'css-class-name',
  mode: 'out-in'  // show animate out before any one comes out
}
```

eg. in our css file, we are having following transition style
```sh
.fade-enter-active, .fade-leave-active {
  transition: opacity .5s;
}
```

then to use in transition property, we use: 

```sh
transition: {
  name: 'fade',
  mode: 'out-in'
}
```

plugins property:

special feature that allows to load certain functionalities and execute certain code before our app is fully rendered and mounted.

create a file inside `plugins/` folder
 
create a global component which we can use in any page without importing and registering in that page

ins short, running code before we mount the root vue instance

`plugins/core-commponents.js`

```sh
import Vue from 'vue'
// importing components
import AppButton from "~/components/UI/AppButton"
import AppControlInput from "~/components/UI/AppControlInput"
import PostList from "~/components/Posts/PostList"
// registering components with their names
Vue.component('AppButton', AppButton)
Vue.component('AppControlInput', AppControlInput)
Vue.component('PostList', PostList)

```

now to register above plugin: 

`nuxt.config.js`

```sh
plugins: [
  '~plugins/core-components.js'
]
```

Note: 
plugins is not just used for registering the global components but also to any kind of js files.

If we want to execute some js code before our application startup, create a plugin

Creating global date filter:
`plugins/date-filter.js`

```sh
import Vue from 'vue'

const months = [
  "January",
  "February",
  "March",
  "April",
  "May",
  "June",
  "July",
  "August",
  "September",
  "October",
  "November",
  "December"
];

const dateFilter = value => {
  return formatDate(value);
};

function formatDate(inputDate) {
  const date = new Date(inputDate);
  const year = date.getFullYear();
  const month = date.getMonth();
  const day = date.getDate();
  const formattedDate = day + ". " + months[month] + " " + year;
  return formattedDate;
}

Vue.filter('date', dateFilter)
```

now to register above plugin: 

```sh
  plugins: [
    '~plugins/core-components.js',
    '~plugins/date-filter.js'
  ],
```
to use in our app: 

```sh
<template>
  <div class="single-post-page">   
    <h6 class="subtitle is-6">Posted by {{ loadedPost.author }} on {{ loadedPost.updatedDate | date }}</h6>                
  </div>
</template>
```

modules property: 

different than plugin.

allows to add convienient features in our nuxt application 

modules can be created by anybody in the community

add modules created by others in our application

modules can be found here: [https://github.com/nuxt-community/awesome-nuxt#modules](https://github.com/nuxt-community/awesome-nuxt#modules)

eg. to add axios module

install axios module:

`yarn add @nuxtjs/axios`

to register installed modules in nuxt.congfig.js

```sh
module.exports = {
  modules: [
    '@nuxtjs/axios', // package name just installed
  ],

  axios: {
    // proxyHeaders: false
       baseURL:  process.env.BASE_URL || 'https://nuxt-blog-28ea5.firebaseio.com',
       credentials: false // doesnot pass any cookies in the backend or donot pass any credentials
  }
}
```

to access axios in our `store.js` use : 

```sh
this.$axios
```

to access axios in `nuxtServerInit` use : 

```sh
context.app.$axios
```

and in response we get data as default: 

```sh
asyncData(context) {
    return context.app.$axios.$get('/posts/' + context.params.postId + '.json')
      .then(data => {
        return {
          loadedPost: { ...data, id: context.params.postId }
        }
      })
      .catch(e => context.error())
  },
```

```sh
addPost(vuexContext, postData) {
        const createdPost = {...postData, updatedDate: new Date()}
        return this.$axios.$post('/posts.json', createdPost)
          .then(data => {
            vuexContext.commit('addPost', { ...createdPost, id: data.name })
          })
          .catch(e => console.log(e))
      },
```