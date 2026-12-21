# Vue.js Fundamentals - Independent Study

[Back to the learning journey](./README.md) | [Certification study notes](./vue-course-homework/README.md)

These notes started with independent tutorials before the certification training. The associated examples are the [CDN app](./vue-project-1/index.html) and [Vue CLI app](./vue-start-spa/). They primarily use Vue's Options API; the certification exercises also use the Composition API.

## Original learning resources

- [Vue.js Tutorial: Beginner to Front-End Developer](https://www.youtube.com/watch?v=1GNsWa_EZdw) and its [example repository](https://github.com/tutsplus/vuejs-tutorial-beginner-to-front-end-developer/tree/main).
- [Vue JS Crash Course](https://www.youtube.com/watch?v=qZXt1Aom3Cs).
- [Official Vue.js Guide](https://vuejs.org/guide/introduction.html) for current explanations and API details.

## Templates, lists, and bindings

[Template syntax](https://vuejs.org/guide/essentials/template-syntax.html) uses interpolation for text. Use `v-bind` or its `:` shorthand for attributes, and [list rendering](https://vuejs.org/guide/essentials/list.html) with a stable key:

```html
<li v-for="link in links" :key="link.href" class="nav-item">
  <a class="nav-link" :href="link.href" :title="`This link goes to ${link.text}`">
    {{ link.text }}
  </a>
</li>
```

Do not use `{{ }}` inside an attribute binding. [Class bindings](https://vuejs.org/guide/essentials/class-and-style.html) accept objects or arrays:

```html
<a class="nav-link" :class="{ active: activePage === index }">Home</a>
<nav :class="[useDarkNavbar ? 'bg-dark' : 'bg-light', 'navbar']"></nav>
```

## Events, methods, and computed properties

[`v-on` / `@`](https://vuejs.org/guide/essentials/event-handling.html) listens for events; `.prevent` prevents the default browser action.

```html
<a href="/" @click.prevent="changeTheme">Change theme</a>
```

In the Options API, methods implement actions and [computed properties](https://vuejs.org/guide/essentials/computed.html) describe derived state:

```js
export default {
  data() {
    return { theme: 'light' }
  },
  computed: {
    navbarClasses() {
      return {
        'navbar-dark': this.theme === 'dark',
        'bg-dark': this.theme === 'dark',
        'navbar-light': this.theme === 'light',
        'bg-light': this.theme === 'light'
      }
    }
  },
  methods: {
    changeTheme() {
      this.theme = this.theme === 'light' ? 'dark' : 'light'
    }
  }
}
```

Bind the computed value with `<nav :class="navbarClasses">`. In Composition API code, `ref` and `computed` serve the same broad purposes; see [reactivity fundamentals](https://vuejs.org/guide/essentials/reactivity-fundamentals.html).

## Components and data flow

Registering a component makes it available to the app; [props](https://vuejs.org/guide/components/props.html) pass data down. In templates, kebab-case attribute names map to camelCase prop names.

```js
app.component('page-viewer', {
  props: ['pageTitle', 'pageContent'],
  template: `
    <div class="container">
      <h1>{{ pageTitle }}</h1>
      <p>{{ pageContent }}</p>
    </div>
  `
})
```

```html
<page-viewer
  :page-title="pages[activePage].pageTitle"
  :page-content="pages[activePage].content"
></page-viewer>
```

The original CDN example passes a callback prop from parent to child:

```html
<!-- Parent -->
<navbar :nav-link-click="(index) => activePage = index"></navbar>

<!-- Inside the navbar component -->
<a href="#" @click.prevent="navLinkClick(index)">Open page</a>
```

Vue also supports [component events](https://vuejs.org/guide/components/events.html), a common way for a child to request that its parent update state. For object or array props, use a factory for the default:

```js
export default {
  props: {
    page: {
      type: Object,
      default: () => ({ pageTitle: '', content: '' })
    }
  }
}
```

## Conditional display and scoped styles

[`v-if`](https://vuejs.org/guide/essentials/conditional.html) creates or destroys the conditional branch; `v-show` keeps it rendered and toggles its display.

```html
<page-viewer v-if="pages.length > 0" :page="pages[activePage]"></page-viewer>
<page-viewer v-show="pages.length > 0" :page="pages[activePage]"></page-viewer>
```

In a single-file component, [`<style scoped>`](https://vuejs.org/api/sfc-css-features.html#scoped-css) scopes selectors to that component:

```vue
<template>
  <h1 class="emphasize">{{ page.pageTitle }}</h1>
</template>

<style scoped>
.emphasize {
  text-decoration: underline;
}
</style>
```

## Project tooling

The historical SPA uses [Vue CLI](https://cli.vuejs.org/) and Bootstrap. Its [README](./vue-start-spa/README.md) documents installation and `npm run serve`. Vue CLI is now in maintenance mode; the Vue team recommends [`npm create vue@latest`](https://vuejs.org/guide/scaling-up/tooling.html#project-scaffolding) for new Vite-based projects.

The original Vue CLI workflow created the project with `vue create vue-start-spa`, installed Bootstrap with `npm install bootstrap`, and imported its CSS in `main.js`:

```js
import '../node_modules/bootstrap/dist/css/bootstrap.css'
```
