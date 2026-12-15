# Lend Hero API

Express and MongoDB backend for users, lending groups, loans and notifications. The server loads routes from `routes/`, request handlers from `controllers/` and Mongoose models from `models/`.

## Local setup

Install Node.js, pnpm and MongoDB. Start a local MongoDB instance, then run from the repository root:

```sh
pnpm install --frozen-lockfile
cp -n .env.example .env
```

Keep any existing local configuration. If you previously checked out a tracked .env, back up your local settings privately before pulling the cleanup commit. Git may remove the tracked file during the update.

Set a unique random development-only JWT_SECRET locally before starting. Do not use the example as-is. Never paste signing keys in issues or logs.

| Setting | Purpose |
| --- | --- |
| NODE_ENV | Local runtime mode |
| PORT | HTTP port for the API |
| MONGO_URI | Local development database URI |
| JWT_SECRET | Required private key material for signing and verifying tokens |
| JWT_EXPIRE | Token lifetime, for example 1d |
| FCM_SERVER_KEY | Supply privately only if using the notification integration |

Run `pnpm dev` for local development or `pnpm start` for the Node entry point. There is no automated test script in package.json.

## Configuration hygiene

Run `git check-ignore .env` and `git ls-files -- .env`. The first should print the path and the second should be empty. Commit only the sanitized template. Inject deployment values through your hosting provider. Removing a file from the latest revision does not erase earlier commits or revoke credentials. Replace any exposed signing key before relying on it and invalidate affected sessions.
