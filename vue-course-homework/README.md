# Vue.js Developer Level I - Certification Study Notes

[Back to the learning journey](../README.md) | [Verify certificate](https://certificates.dev/vuejs/certificates/9dd9e1d1-bd42-4abb-888d-6cdea95af6bb) | [Official certification](https://certificates.dev/vuejs/)

## Certification journey

I began by studying Vue.js on my own, then enrolled in paid certification training and practiced with the exercises I saved in this repository. I sat for the exam and earned my **Vue.js Developer Level I** certificate on **December 30, 2024**.

- [View my certificate](./Vue%20JS%20Developer%20Certification%20-%20Udara%20Alwis.png)
- [Verify my certificate online](https://certificates.dev/vuejs/certificates/9dd9e1d1-bd42-4abb-888d-6cdea95af6bb)

My certificate names Certificates.dev, Vue School, and Vue.js. Vue School's [program announcement](https://vueschool.io/articles/news/the-official-vue-js-certification-program-is-announced/) describes the partnership with the Vue.js organization; the [certification page](https://certificates.dev/vuejs/) describes collaboration with the Vue core team and review by Evan You.

### About preparation and the exam

The provider describes an official preparation guide, optional paid self-study training, and optional live bootcamps. Its [2024 preparation overview](https://certificates.dev/blog/what-does-it-take-to-pass-the-certification) describes practice quizzes, locally downloadable coding challenges, and a shorter trial exam. The certification page describes an online, proctored exam combining multiple-choice questions and practical coding exercises. Check the provider for current terms, availability, and exam details: today's offerings may differ from those in 2024.

I kept my saved exercises under their original **Day 1-3** folder names. Their metadata identifies material from chapters 1, 2, 3 and 5, plus one unnumbered challenge; I do not have a chapter 4 exercise identified here. These are my study notes and saved practice projects, not the official syllabus or exam questions.

## Study notes

I organized the topics below around my projects and linked them to the Vue documentation. My [independent-study notes](../vue-basics.md) contain additional examples and the original tutorial links.

### 1. Vue.js essentials

#### Creating an application

- [`createApp`](https://vuejs.org/guide/essentials/application.html) creates the application instance; mount it on a DOM element. A CDN example can run without a build step, while a Vite project compiles single-file components.
- The [quick start](https://vuejs.org/guide/quick-start.html) explains both approaches. Keep the existing Vue CLI project for reference; use [create-vue](https://vuejs.org/guide/scaling-up/tooling.html#project-scaffolding) for new projects.

#### Templates and rendering

- [Template syntax](https://vuejs.org/guide/essentials/template-syntax.html) interpolates text with `{{ }}`; bind attributes with `v-bind` or `:` rather than interpolation inside an attribute.
- [Conditional rendering](https://vuejs.org/guide/essentials/conditional.html) differs between `v-if`, which creates and destroys a branch, and `v-show`, which toggles CSS display.
- [List rendering](https://vuejs.org/guide/essentials/list.html) uses `v-for`; provide a stable, unique `:key` when rendering stateful elements or components.
- [Class and style bindings](https://vuejs.org/guide/essentials/class-and-style.html) can use objects and arrays to express UI state.

#### State and interaction

- In the Composition API, use [`ref` and `reactive`](https://vuejs.org/guide/essentials/reactivity-fundamentals.html) for state; JavaScript accesses a ref through `.value`, while templates unwrap top-level refs.
- [`computed`](https://vuejs.org/guide/essentials/computed.html) represents derived state and caches its result based on reactive dependencies. Use methods for actions, not to store a redundant derived value.
- [Event handling](https://vuejs.org/guide/essentials/event-handling.html) uses `@` as shorthand for `v-on`; modifiers such as `.prevent` describe common event behavior.
- [Form bindings](https://vuejs.org/guide/essentials/forms.html) use `v-model` to synchronize inputs and state. Select input types and modifiers deliberately.

**My practice:** Day 1 movie and rating exercises; Day 2 movie form and polish exercises.

### 2. Vue.js components

#### Composition and data flow

- A [single-file component](https://vuejs.org/guide/scaling-up/sfc.html) groups template, logic, and styles. Split a UI into components along meaningful responsibilities.
- [Props](https://vuejs.org/guide/components/props.html) pass data from parent to child. Treat them as read-only; use factory functions for mutable object or array defaults.
- [Component events](https://vuejs.org/guide/components/events.html) communicate changes from child to parent. Declare the events the component emits and update the owning state in the parent.
- A component's [`v-model`](https://vuejs.org/guide/components/v-model.html) connects a value prop and update event; understand the `modelValue` / `update:modelValue` convention as well as `defineModel`.
- [Slots](https://vuejs.org/guide/components/slots.html) let a parent supply reusable content. [Scoped CSS](https://vuejs.org/api/sfc-css-features.html#scoped-css) limits selectors to a component's rendered elements.

**My practice:** Day 2 component extraction, form extraction, and reusable modal exercises; the Day 3 rating input challenge.

### 3. Intermediate Vue.js

#### Side effects and DOM access

- [Watchers](https://vuejs.org/guide/essentials/watchers.html) react to state changes for side effects; use computed properties for derived values. Clean up side effects when they are no longer needed.
- [Lifecycle hooks](https://vuejs.org/guide/essentials/lifecycle.html) run at stages such as mounting and unmounting. DOM-dependent work belongs after the relevant element has mounted.
- [Template refs](https://vuejs.org/guide/essentials/template-refs.html) provide access to an element or component instance after rendering; account for elements that are conditionally absent.
- [Custom directives](https://vuejs.org/guide/reusability/custom-directives.html) are appropriate for reusable low-level DOM behavior, not a substitute for components or composables.

#### Transitions and debugging

- [`<Transition>`](https://vuejs.org/guide/built-ins/transition.html) applies enter and leave behavior around a single element or component. Test both directions and the associated CSS.
- Use [Vue Devtools](https://vuejs.org/guide/scaling-up/tooling.html#browser-devtools), browser developer tools, and the project's tests to inspect state and reproduce issues. A saved bug exercise may intentionally contain broken or incomplete code.

**My practice:** Day 3 focus, modal transition, custom directive, and debugging exercises.

### 4. Applying the concepts

- For interactive widgets, separate the source of truth from derived display and exercise keyboard as well as pointer interaction.
- For forms, validate inputs and keep the data flow explicit between the form and its parent.
- For debugging, reproduce the observed behavior, inspect reactive state and events, make a focused change, and rerun the available checks.
- [Vue's testing guide](https://vuejs.org/guide/scaling-up/testing.html) explains the roles of unit, component, and end-to-end tests.

**My practice:** Day 3 quiz, countdown, tic-tac-toe, rating input, and bug-fix exercises.

## Exercise index

I kept each exercise as an independent project with its own README, checklist, package manifest, and lockfile. The chapter labels below come from the saved exercise metadata; the presence of a folder or checklist does not necessarily mean I completed that exercise.

### Day 1

| Exercise | Saved chapter | Focus |
| --- | --- | --- |
| [Create a Movie Rating App](./Day%201/create-a-movie-rating-app/) | 1 - Vue.js Essentials | Lists and rendering |
| [Make Interactive Ratings](./Day%201/make-interactive-ratings-1/) | 1 - Vue.js Essentials | Events and state |
| [Improve the Rating UX](./Day%201/improve-the-rating-ux-1/) | 1 - Vue.js Essentials | Rating interaction |

### Day 2

| Exercise | Saved chapter | Focus |
| --- | --- | --- |
| [Code a Create Movie Form](./Day%202/code-a-create-movie-form-1/) | 1 - Vue.js Essentials | Forms |
| [Polish Your App](./Day%202/polish-your-app-1/) | 1 - Vue.js Essentials | UI refinement |
| [Extract Components](./Day%202/extract-components-1/) | 2 - Vue.js Components | Component structure |
| [Extract Form Component](./Day%202/extract-form-component-1/) | 2 - Vue.js Components | Form components |
| [Reusable Modal Component](./Day%202/reusable-modal-component-1/) | 2 - Vue.js Components | Reusable UI |

### Day 3

| Exercise | Saved chapter | Focus |
| --- | --- | --- |
| [Bug Found](./Day%203/bug-found-1/) | 3 - Intermediate Vue.js | Debugging |
| [Form Focus](./Day%203/form-focus-1/) | 3 - Intermediate Vue.js | DOM focus |
| [Modal Transitions](./Day%203/modal-transitions-1/) | 3 - Intermediate Vue.js | Transitions |
| [Multiple Choice Quiz](./Day%203/multiple-choice-quiz-1/) | 5 - Challenge Roundup | Interactive state |
| [New Years Countdown](./Day%203/new-years-countdown-1/) | 5 - Challenge Roundup | Countdown UI |
| [Profile Form Bug](./Day%203/profile-form-bug-1/) | 5 - Challenge Roundup | Form debugging |
| [Shopping Cart Bug](./Day%203/shopping-cart-bug-1/) | 5 - Challenge Roundup | Cart debugging |
| [Task List Bug](./Day%203/task-list-bug-1/) | 5 - Challenge Roundup | List debugging |
| [Tic-Tac-Toe](./Day%203/tic-tac-toe-1/) | 5 - Challenge Roundup | Game state |
| [Vue Custom Directive](./Day%203/vue-custom-directive-1/) | 5 - Challenge Roundup | Directives |
| [Rating Input Feature Challenge](./Day%203/pcrtyvq9--run/) | Not specified | Component model and keyboard input |

## Running an exercise

Choose one project and run commands from that folder, for example:

```powershell
cd "vue-course-homework\Day 1\create-a-movie-rating-app"
npm ci
npm run dev
```

Use the local Vite URL printed in the terminal. The project scripts also provide `npm run build` and `npm run test:unit`; Vitest may run in watch mode, so use `npm run test:unit -- --run` for a single run. The rating input challenge does not currently have a checked-in test file. The `lint` script uses `--fix` and can modify files.

Dependencies and Node requirements have changed since the original course. The exercises declare Node.js 22.12 or later within the 22.x series, 24.x, or 26 and later; check the chosen project's `package.json` and lockfile. Each exercise is a separate installation. The files are learning snapshots and may include unfinished or intentionally broken challenges; passing the certification does not imply every local project builds or every test passes.

As of December 21, 2026, the exercise lockfiles have been updated and all projects build, but some existing test suites are empty, incomplete, or failing. Dependency audits still report vulnerabilities, including high-severity findings in the rating input challenge's Vue Devtools dependencies. The separate Vue CLI app also retains high and critical findings in its legacy toolchain. Review current audit results before running or reusing these projects; dependency updates alone do not guarantee they are safe.

## Sources and further reading

- [Certificates.dev: Vue.js Certification](https://certificates.dev/vuejs/) - current credential, preparation options, and exam information.
- [Certificates.dev: What Does It Take to Pass the Certification?](https://certificates.dev/blog/what-does-it-take-to-pass-the-certification) - 2024 description of the preparation guide, self-study, trial exam, and bootcamp.
- [Vue School: Official Vue.js Certification Program announcement](https://vueschool.io/articles/news/the-official-vue-js-certification-program-is-announced/) - background on the partnership.
- [Vue.js Guide](https://vuejs.org/guide/introduction.html) - current framework documentation and examples for both Options and Composition APIs.
