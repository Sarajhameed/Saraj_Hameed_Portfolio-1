# Afghan Community Support Platform

Next.js + Firebase MVP for supporting Afghan residents in Georgia with trusted help requests, volunteer coordination, resource discovery, and transparent donations.

## What is included

- Mobile-first community landing page with large primary actions
- Multilingual UI using JSON dictionaries for English, Dari, and Pashto
- Help request intake flow with urgency and anonymous request support
- Volunteer onboarding and verification workflow
- Searchable resource directory
- Donation flow with Stripe-ready API integration and case-based funding data
- Admin dashboard starter with trust, safety, and transparency cues
- Firebase Auth and Firestore helpers
- Next.js API routes for requests, volunteers, resources, donations, and notifications

## Project structure

```text
afghan-community-platform/
├── app/
│   ├── api/
│   ├── admin/
│   ├── donate/
│   ├── offer-help/
│   ├── request-help/
│   ├── resources/
│   ├── sign-in/
│   ├── globals.css
│   ├── layout.js
│   └── page.js
├── components/
│   ├── forms/
│   ├── layout/
│   ├── sections/
│   └── ui/
├── lib/
│   ├── data/
│   ├── firebase/
│   ├── i18n/
│   └── stripe.js
├── public/locales/
├── .env.example
├── firestore.rules
└── package.json
```

## Firestore collections

### `users`

- `id`
- `fullName`
- `email`
- `phone`
- `role` (`user`, `volunteer`, `admin`)
- `preferredLanguage` (`en`, `fa`, `ps`)
- `county`
- `createdAt`
- `lastLoginAt`

### `helpRequests`

- `id`
- `requesterId`
- `anonymous`
- `category`
- `urgency`
- `description`
- `location`
- `preferredLanguage`
- `contactMethod`
- `status` (`pending`, `assigned`, `completed`)
- `assignedVolunteerId`
- `fundraisingEnabled`
- `fundraisingGoal`
- `fundraisingRaised`
- `createdAt`
- `updatedAt`

### `volunteers`

- `id`
- `userId`
- `fullName`
- `skills`
- `availability`
- `languages`
- `county`
- `verified`
- `verificationNotes`
- `activeAssignments`
- `createdAt`

### `resources`

- `id`
- `name`
- `category`
- `description`
- `county`
- `address`
- `phone`
- `website`
- `languages`
- `verified`
- `updatedAt`

### `donations`

- `id`
- `donorName`
- `email`
- `amount`
- `currency`
- `campaignId`
- `campaignTitle`
- `status`
- `paymentProvider`
- `receiptUrl`
- `createdAt`

## Local development

1. Open the project folder:

   ```bash
   cd "New Practice Project/afghan-community-platform"
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a local env file:

   ```bash
   copy .env.example .env.local
   ```

4. Add Firebase and Stripe keys.

5. Start the app:

   ```bash
   npm run dev
   ```

6. Visit `http://localhost:3000`

## Deploy to Vercel

1. Push the folder to GitHub.
2. Import the repository into Vercel.
3. Set the same environment variables from `.env.example`.
4. Add your Firebase project credentials and Stripe keys in Vercel.
5. Deploy.

## Notes for production hardening

- Connect `app/api/notifications` to Twilio or your preferred email provider.
- Add Firebase App Check, reCAPTCHA, and rate limiting.
- Restrict admin routes with Firebase session cookies or middleware.
- Add moderation logs and reporting review queues.
- Add Stripe webhook handling for authoritative donation reconciliation.
- Keep the emergency disclaimer visible: this platform does not replace 911 or emergency care.

