**Create Nuxt App**

`yarn create nuxt-app <my-project>`

**Adding Bulma with Fontawesome to a `Nuxt.JS` project**

**First things first, installing dependencies**
Production dependencies:
`yarn add bulma font-awesome` 
Development dependencies:
`yarn add sass-loader node-sass -D`

**Customizing Bulma**

Create a new file under `assets/css/main.scss`

**Customizing Bulma**

`@import '~bulma/sass/utilities/initial-variables';`
`@import '~bulma/sass/utilities/functions';`

`// customize styles`
`$black: #343434;`

`@import '~bulma';`

**Adding Bulma customization**

`/*`
  `** Global CSS`
  `*/`
  `css: [`
    `{ src: '~/assets/css/main.scss', lang: 'scss' },`
    `{ src: 'font-awesome/scss/font-awesome.scss', lang: 'scss' }`
  `],`

Disable `postcss-url`

`build: {`
    `/*`
    `** You can extend webpack config here`
    `*/`
    `postcss: {`
      `plugins: {`
        `// Disable `postcss-url``
        `'postcss-url': false`
      `}`
    `}`
`}`