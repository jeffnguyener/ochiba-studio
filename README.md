Ochiba Studio is an e-commerce application designed for photographers with extra perks. It was built with HTML/CSS, React, JavaScript, NodeJS, PostgreSQL, Redux, Amazon S3, & Stripe-checkout. This app allows the admin to communicate to their clients and showcase their art of photography. The client can also purchase packages to book their photoshoot via Stripe-checkout which automatically sends the admin a notification of the purchase.

## Local frontend development

Use Node.js 22 locally to match the version selected in the Netlify project settings. The required major version is also declared in `package.json`.

```sh
nvm install 22
nvm use 22
npm ci
npm start
```

Netlify publishes the React frontend. Account, shopping, upload, and payment flows require the legacy Express backend to run separately with its service configuration.
