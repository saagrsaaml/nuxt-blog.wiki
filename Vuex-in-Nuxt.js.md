**`Classic Mode:`**

create `index.js `in `store/folder`
one store and one module for the app
define mutations,  actions and getters in index.js

**`Modules Mode:`**

create multiple .js files in the `store/folder`
every .js file becomes a namespaced module 


create `index.js `in `store/folder`
```sh
import Vuex from 'vuex'

const createStore = () =>{
  return new Vuex.Store({
    state: {
      loadedPosts: []
    },
    mutations: {
      setPosts(state, posts) {
        state.loadedPosts = posts
      }
    },
    actions: {
      setPosts(vuexContext, posts) {
        vuexContext.commit('setPosts', posts)
      }
    },
    getters: {
      loadedPosts(state) {
        return state.loadedPosts
      }
    }
  })
}

export default createStore
```

**To set state:**
`this.$store.dispatch('setPosts', this.loadedPosts)`

**To get state:**
`this.$store.getters.loadedPosts`