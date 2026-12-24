# Vault: Goal-Driven Savings App

Vault is a savings accountability web app. You set a savings goal, log your
progress, and earn a reward only if you fully reach the goal by its deadline.

**Live demo:** https://vault-savings-app.vercel.app/

> Vault is a college project. It does not hold or move real money, and rewards
> are only calculated and displayed. Please use sample data and a unique
> password in the demo.

<img width="1600" height="2000" alt="vault-collage" src="https://github.com/user-attachments/assets/33d1dc3b-595c-47d9-a96d-443e2cd71e9d" />

## How it works

1. Create an account and sign in.
2. Enter your monthly income and expenses.
3. Set one savings goal with a deadline 1 to 4 months away.
4. Log your savings and follow your progress on the dashboard.
5. A daily job settles goals once their deadline has passed.

| Plan    | Reward on a completed goal |
|---------|----------------------------|
| Free    | 1%                         |
| Premium | 3%                         |

Goals that are not fully met earn nothing. There is no partial credit.

## Security

- Dashboard, onboarding, billing and settings routes require a signed-in user
- Sessions expire after 15 minutes
- Passwords are salted and hashed with scrypt, never stored as plain text
- The goal settlement endpoint requires a secret token

**Known limits:** email verification and password recovery are not available yet.

## Tech stack

- **App:** Next.js, React, TypeScript, Tailwind CSS
- **Auth:** NextAuth.js (Auth.js) with email and password
- **Database:** PostgreSQL with Prisma
- **Testing:** Vitest and Playwright
- **Hosting and CI:** Vercel and GitHub Actions

Stripe billing for the Premium plan is still in progress.

## Run it locally

You need Node.js 20 or newer and a PostgreSQL database.

1. Clone the repo and install dependencies:

   ```bash
   git clone https://github.com/itsmep4rth/vault-savings-app.git
   cd vault-savings-app
   npm install
   ```

2. Copy the example environment file:

   ```bash
   cp .env.example .env
   ```

   Then fill in these values:

   | Variable          | What it is                                  |
   |-------------------|---------------------------------------------|
   | `DATABASE_URL`    | PostgreSQL connection string                |
   | `NEXTAUTH_SECRET` | Long random string used to protect sessions |
   | `NEXTAUTH_URL`    | `http://localhost:3000`                     |
   | `CRON_SECRET`     | Long random string for the settlement job   |

   Never commit your `.env` file.

3. Set up the database and start the app:

   ```bash
   npx prisma generate
   npx prisma migrate deploy
   npm run dev
   ```

4. Open http://localhost:3000.

## Run the tests

```bash
npm test            # unit and integration tests
npm run test:e2e    # browser tests (needs a separate test database)
```

## Team

| Name                   | Main area                                           |
|------------------------|-----------------------------------------------------|
| Parth Chavan           | Route protection, onboarding, first Google login    |
| Jemor Colin Ballentine | Goals, savings, dashboard, email and password login |
| Sanjar Yakshimuradov   | Rewards, goal settlement, CI                        |
| Sumit Dahiya           | Stripe billing                                      |

See [ARCHITECTURE.md](ARCHITECTURE.md) for more on how the app is designed.
