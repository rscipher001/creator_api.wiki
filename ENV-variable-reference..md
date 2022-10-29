Env variables are self explanatory, here is list of each env variable and what it does.
- `APP_NAME`- String, required, It is name of the application, used in mails.
- `HOST` - String, required, Hostname where app runs, for most people it should be set to `localhost`, you can also set `0.0.0.0` (Only if you know what you are doing)
- `PORT`- Number, required, max: 65536, port on which the service runs, use default 3000 or whatever you want.
- `NODE_ENV`- String, required, enum: 'development', 'production' and 'test'.
- `APP_KEY` - Env.schema.string(),
  CACHE_VIEWS: Env.schema.boolean(),
  UI_URL: Env.schema.string(), // Used in mail
  AUTO_VERIFY_EMAIL: Env.schema.boolean(),

  DB_CONNECTION: Env.schema.enum(['mysql'] as const),
  DB_DEBUG: Env.schema.boolean.optional(),
  MYSQL_HOST: Env.schema.string({ format: 'host' }),
  MYSQL_PORT: Env.schema.number(),
  MYSQL_USER: Env.schema.string(),
  MYSQL_PASSWORD: Env.schema.string.optional(),
  MYSQL_DB_NAME: Env.schema.string(),

  PROJECT_PATH: Env.schema.string(),

  MAIL_FROM_ADDRESS: Env.schema.string({ format: 'email' }),
  SMTP_HOST: Env.schema.string(),
  SMTP_PORT: Env.schema.number(),
  SMTP_USERNAME: Env.schema.string(),
  SMTP_PASSWORD: Env.schema.string(),

  REDIS_CONNECTION: Env.schema.enum(['local'] as const),
  REDIS_HOST: Env.schema.string({ format: 'host' }),
  REDIS_PORT: Env.schema.number(),
  REDIS_PASSWORD: Env.schema.string.optional(),

  ENABLE_HOSTING: Env.schema.boolean.optional(),
  HOSTING_UI_DOMAIN: Env.schema.string.optional({ format: 'host' }),
  HOSTING_API_DOMAIN: Env.schema.string.optional({ format: 'host' }),
  ROOT_MYSQL_HOST: Env.schema.string.optional(),
  ROOT_MYSQL_PORT: Env.schema.number.optional(),
  ROOT_MYSQL_PASSWORD: Env.schema.string.optional(),

  STRIPE_SECRET_KEY: Env.schema.string(),

  GIT_REPO_API_ADONIS: Env.schema.string(),
  GIT_REPO_WEB_ADONIS: Env.schema.string(),
  GIT_REPO_SPA_VUE_BUEFY: Env.schema.string(),
})
