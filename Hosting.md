# Production Deployment

PW is built with Nuxt.js which lets you choose between three modes to deploy your application: SSR, Static Generated, or SPA.

## Server-Side Rendered Deployment (Universal SSR)
To deploy, instead of running nuxt, you probably want to build ahead of time. Therefore, building and starting are separate commands:

```
nuxt build
nuxt start
```

## Static Generated Deployment (Pre-rendered)

Nuxt.js gives you the ability to host your web application on any static hosting.

To generate our web application into static files:

```
npm run generate
```

It will create a dist folder with everything inside ready to be deployed on a static hosting site.
To return a non-zero status code when a page error is encountered and let the CI/CD fail the deployment or build, you can use the --fail-on-error argument.

```
npm run generate --fail-on-error

// OR

yarn generate --fail-on-error
```

## Single Page Application Deployment (SPA)
`nuxt generate` still needs its SSR engine during build/generate time while having the advantage of having all our pages pre rendered, and have a high SEO and page load score. The content is generated at build time. For example, we can't use it for applications where content depends on user authentication or a real time API (at least for the first load).

The SPA idea is simple! When SPA mode is enabled and we run build, generation automatically starts after the build. This generation contains common meta and resource links, but not page content.

1. Run `npm run build`.
2. Deploy the created `dist/` folder to your static hosting like Surge, GitHub Pages or nginx.

[Read more on Nuxt commands](https://nuxtjs.org/guide/commands)

---

# How to deploy
- [GitHub Pages](https://nuxtjs.org/faq/github-pages)
- [Netlify](https://nuxtjs.org/faq/netlify-deployment)
- [Now](https://nuxtjs.org/faq/now-deployment)
- [Surge](https://nuxtjs.org/faq/surge-deployment)

[Read more on Nuxt Deployment](https://nuxtjs.org/faq)

## Firebase Dependency
Essential features are coupled with the Auth + Sync features provided by Firebase.

- Update `.env.example` file found in repository's root directory with your own keys and rename it to `.env`.

_Sample keys only works with the production build._

To disable Firebase functionalities, comment out all instances Firebase invocation in application code. I'm working on finding a way to turn off Firebase facilities implicitly.

`.env` is kept and is optional. If you or your team wants to host a seperate custom version, update env with your own keys.