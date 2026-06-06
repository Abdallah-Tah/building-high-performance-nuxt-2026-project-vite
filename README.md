# Building a High-Performance Nuxt 2026 Project with Vite

Companion repository for the Build With Abdallah tutorial:

https://buildwithabdallah.com/tutorials/building-high-performance-nuxt-2026-project-vite

## Contents

- `README.md` - tutorial text and source link
- `snippets/` - code blocks extracted from the tutorial

## Tutorial

```markdown
# Building a High-Performance Nuxt 2026 Project with Vite

In today's fast-paced web development environment, building applications that are both high-performance and maintainable is crucial. Nuxt 2026, the latest iteration of the popular Nuxt.js framework, offers enhanced features and capabilities for building server-side rendered (SSR) and static web applications. Coupled with Vite, a modern build tool that provides lightning-fast development and optimized production builds, you can achieve outstanding performance and developer experience.

This tutorial will guide you through setting up a new Nuxt 2026 project with Vite, focusing on creating a high-performance application from scratch. We'll cover the initial setup, project structure, and essential configurations to get your project up and running.

## Prerequisites

Before we begin, ensure you have the following installed on your system:

- **Node.js (version 18 or later)**: You can download it from the [official Node.js website](https://nodejs.org/).
- **npm (version 9 or later)**: Installed automatically with Node.js.
- **Git**: For version control and cloning repositories.

To verify that you have these installed, run the following commands in your terminal:

```bash
node -v
npm -v
git --version
```

If any of these are not installed, you can install them using the following commands:

For Node.js and npm:

```bash
# Using Homebrew on macOS
brew install node

# Using apt on Ubuntu
sudo apt update
sudo apt install nodejs npm
```

For Git:

```bash
# Using Homebrew on macOS
brew install git

# Using apt on Ubuntu
sudo apt update
sudo apt install git
```

## Project Structure

Once we set up our Nuxt 2026 project, it will have the following structure:

```
nuxt-vite-project/
├── assets/
├── components/
├── layouts/
├── middleware/
├── pages/
├── plugins/
├── static/
├── store/
├── nuxt.config.js
└── package.json
```

This structure is typical for a Nuxt project, where each directory serves a specific purpose in the application lifecycle.

## Step 1: Initialize a New Nuxt 2026 Project

First, we need to create a new Nuxt 2026 project. We'll use npm to scaffold our application.

```bash
npx create-nuxt-app@next nuxt-vite-project
```

Follow the prompts to configure your project. Make sure to select Vite as the build tool when prompted.

### Explanation

The `npx create-nuxt-app@next` command initializes a new Nuxt project using the latest version of the create-nuxt-app tool. By specifying `@next`, we ensure that we're using the latest features, including Vite integration.

## Step 2: Install and Configure Vite

Once the project is created, navigate into the project directory and install Vite as a development dependency.

```bash
cd nuxt-vite-project
npm install --save-dev vite
```

Next, open the `nuxt.config.js` file and add the Vite configuration:

```javascript
export default {
  buildModules: [
    '@nuxtjs/vite'
  ],
  vite: {
    // Vite-specific options
  }
}
```

### Explanation

By installing Vite and configuring it in `nuxt.config.js`, we enable Vite as the build tool for our Nuxt project. This setup allows us to leverage Vite's fast hot module replacement (HMR) and optimized builds.

## Step 3: Create Your First Page

Nuxt uses a file-based routing system, which means you can create a new page by simply adding a file to the `pages` directory.

Create a new file `pages/index.vue` with the following content:

```vue
<template>
  <div>
    <h1>Welcome to Nuxt 2026 with Vite!</h1>
    <p>This is your first page.</p>
  </div>
</template>

<script>
export default {
  name: 'HomePage'
}
</script>

<style scoped>
h1 {
  color: #42b983;
}
</style>
```

### Explanation

This simple Vue component serves as the homepage of your application. By placing it in the `pages` directory, Nuxt automatically creates a route for it. The `<style scoped>` block ensures that the styles apply only to this component.

Now you have a basic Nuxt 2026 project set up with Vite as the build tool, and you've created your first page. In the next steps, we'll explore more advanced configurations and features.
```

```markdown
## Step 4: Add a Vuex Store

Nuxt 2026 supports Vuex for state management. To set up a Vuex store, create an `index.js` file inside the `store` directory.

```javascript
// store/index.js
export const state = () => ({
  counter: 0
})

export const mutations = {
  increment(state) {
    state.counter++
  }
}

export const actions = {
  increment({ commit }) {
    commit('increment')
  }
}
```

### Explanation

This setup creates a simple Vuex store with a `counter` state, a mutation to increment the counter, and an action that commits the mutation. Nuxt automatically recognizes the `store` directory and initializes Vuex for you.

## Step 5: Integrate Tailwind CSS

To enhance the styling of your application, you can integrate Tailwind CSS. First, install Tailwind CSS and its dependencies.

```bash
npm install -D tailwindcss@latest postcss@latest autoprefixer@latest
npx tailwindcss init
```

Then configure Tailwind CSS by adding the following content to the `tailwind.config.js` file:

```javascript
// tailwind.config.js
module.exports = {
  content: [
    './components/**/*.{vue,js}',
    './layouts/**/*.vue',
    './pages/**/*.vue',
    './plugins/**/*.{js,ts}',
    './nuxt.config.{js,ts}'
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

Add Tailwind CSS to your project by including it in the `assets/css/tailwind.css` file:

```css
/* assets/css/tailwind.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

Finally, include this CSS file in your `nuxt.config.js`:

```javascript
// nuxt.config.js
export default {
  buildModules: [
    '@nuxtjs/vite'
  ],
  css: [
    '@/assets/css/tailwind.css'
  ],
  vite: {
    // Vite-specific options
  }
}
```

### Explanation

By installing and configuring Tailwind CSS, you can utilize utility-first styling in your Nuxt application. The configuration ensures that Tailwind processes all your component files for classes.

## Step 6: Deploy Your Application

To deploy your Nuxt 2026 application, you need to build it for production. Run the following command:

```bash
npm run build
```

This command generates a `dist` directory containing your production-ready application. You can deploy this directory to any static hosting service, such as Vercel, Netlify, or AWS S3.

### Explanation

Building your project optimizes the application for performance, including minifying the code and pre-rendering pages.

## Complete Working Example

Here's a summary of the key files in your project:

### `nuxt.config.js`
```javascript
export default {
  buildModules: [
    '@nuxtjs/vite'
  ],
  css: [
    '@/assets/css/tailwind.css'
  ],
  vite: {
    // Vite-specific options
  }
}
```

### `store/index.js`
```javascript
export const state = () => ({
  counter: 0
})

export const mutations = {
  increment(state) {
    state.counter++
  }
}

export const actions = {
  increment({ commit }) {
    commit('increment')
  }
}
```

### `tailwind.config.js`
```javascript
module.exports = {
  content: [
    './components/**/*.{vue,js}',
    './layouts/**/*.vue',
    './pages/**/*.vue',
    './plugins/**/*.{js,ts}',
    './nuxt.config.{js,ts}'
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

### `assets/css/tailwind.css`
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## Common Errors and Fixes

### Error: "Module not found: Error: Can't resolve 'vite'"

**Fix**: Ensure Vite is correctly installed. Run `npm install --save-dev vite`.

### Error: "Cannot find module 'tailwindcss'"

**Fix**: Make sure you have installed Tailwind CSS and its dependencies. Run `npm install -D tailwindcss@latest postcss@latest autoprefixer@latest`.

### Error: "Unexpected token '<'"

**Fix**: This often indicates a missing or misconfigured route. Check that your page files are correctly placed in the `pages` directory and that they contain valid Vue template syntax.

## Conclusion

You've successfully set up a high-performance Nuxt 2026 project with Vite, integrated Vuex for state management, and added Tailwind CSS for styling. This foundational setup allows you to build scalable and maintainable web applications.

## Sources

- [Nuxt.js Official Documentation](https://nuxt.com/docs)
- [Vite Documentation](https://vitejs.dev/guide/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
```
