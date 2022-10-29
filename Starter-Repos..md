Both backend and frontend is created from starter projects, you can customize strater by updating the `.env` files.

- API starter: https://github.com/SecureSnowball/creator_adonis_api_starter
- SPA starter: https://github.com/SecureSnowball/creator_vue_spa_starter_next
- Web starter: https://github.com/SecureSnowball/creator_adonis_web_starter

API starter is for APIs, SPA starter is for SPAs. Web starter is for traditional projects where UI is rendered by the backend and cookies are used for auth, Web starter supports everything that API starter supports.

## Backend Tech stack information
Both API and web starter are using Adonis JS https://adonisjs.com/ for the following reasons.
- Has amazing typescript support, even env variable are types so need to worry about making typo.
- Great mailer support, you can use any mail service you want.
- Great storage support, you can use any major cloud storage provider you want, local storage works too.
- Logging support, you get request scoped logging support out of the box.
- It provides great development experience by providing linter and formatter that works great.
- Familiar and powerful template engine.

## Frontend tech stack information.
- Uses Vue 2 (I know it is not the latest version anymore)
- Uses Buefy https://buefy.org/, the most sensibly built UI library for frontend.
- Vuex and Vue router are generated