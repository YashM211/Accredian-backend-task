# Course Referral API

A TypeScript backend assignment for submitting course referrals, saving them in MySQL and sending email notifications.

## Implemented flow

1. Validate an incoming referral using Zod.
2. Check whether the recipient email has already been referred.
3. Save the referral with Prisma.
4. Send a notification through Nodemailer (Gmail transport).

## Tech stack

Node.js · Express · TypeScript · Prisma · MySQL · Zod · Nodemailer

## Local setup

```sh
git clone https://github.com/YashM211/Accredian-backend-task.git
cd Accredian-backend-task
npm ci
cp .env.sample .env
```

Set `DATABASE_URL` to a development MySQL database and configure `EMAIL_USER` and `EMAIL_PASS` with test mail credentials. Never commit credentials. Initialize the development schema using `npx prisma db push`, then run:

```sh
npm run dev
```

The default port is 3001. To compile and run the JavaScript build, use `npm run build` followed by `npm start`.

## API

`POST /api/referrals`

Example request body (use addresses you control in local tests):

```json
{
  "referrerName": "Example Referrer",
  "referrerEmail": "referrer@example.com",
  "refereeName": "Example Recipient",
  "refereeEmail": "recipient@example.com"
}
```

Invalid input returns HTTP 400. A successful email notification returns a success response; duplicate referrals return a response with `success: false`.

## Repository layout

- [src/index.ts](src/index.ts): validation, referral endpoint and email flow.
- [prisma/schema.prisma](prisma/schema.prisma): referral data model.
- [.env.sample](.env.sample): environment variable names.

## Limitations and next steps

This assignment is a prototype. Before public deployment, add authentication, request throttling, a database uniqueness constraint for duplicate prevention under concurrency, automated tests, and a retryable notification mechanism. The database write currently precedes mail delivery, so mail failure can leave a saved referral.
