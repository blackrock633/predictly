# Predictly

Predictly is an open-source, easily configurable infrastructure template for running small-scale, local prediction markets (e.g. school events, local competitions, game shows). It runs on Next.js, Supabase, and Stripe.

## Features
- **Pari-Mutuel Betting**: Odds are calculated dynamically based on the total pool, guaranteeing the house never goes bust and payouts are automatically distributed proportionally.
- **Dynamic Config**: Easily re-brand the market by editing `src/config/site.ts`.
- **Live Markets**: Real-time odds updates using Supabase subscriptions.
- **Admin Dashboard**: Manage entities, resolve markets, and distribute payouts with built-in admin controls.
- **Stripe Integration**: Allow users to deposit funds into their prediction wallet securely.

## Getting Started

Because Predictly is designed to be fully self-hosted, you will need to create your own free accounts for the necessary backend infrastructure. 

### 1. Database Setup (Supabase)
1. Create a new project on [Supabase](https://supabase.com/).
2. Navigate to the **SQL Editor** in your Supabase dashboard.
3. Copy the contents of `supabase/schema.sql` from this repository and run it. This will create all necessary tables (`profiles`, `candidates`, `bets`, `transactions`) and set up Row Level Security.
4. Copy the contents of `supabase/seed.sql` and run it to add test candidates (optional).
5. Go to **Authentication -> Providers** and configure your preferred login methods (e.g., Email, Google).
6. Go to **Project Settings -> API** and copy your `Project URL`, `anon public key`, and `service_role secret`.

### 2. Payments Setup (Stripe)
1. Create a [Stripe](https://stripe.com/) account.
2. In the Stripe Dashboard, get your **Publishable Key** and **Secret Key**.
3. Create a Webhook endpoint pointing to `https://<YOUR_DEPLOYED_URL>/api/webhooks/stripe`.
4. Listen for the `checkout.session.completed` event.
5. Get the **Webhook Signing Secret**.

### 3. Environment Variables
Create a `.env.local` file in the root of your project and populate it with your keys:

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret

# Admin Access
NEXT_PUBLIC_ADMIN_EMAIL=your_email@example.com
ADMIN_EMAIL=your_email@example.com
ADMIN_PASSCODE=your_secure_passcode
```

### 4. Site Branding
Open `src/config/site.ts` and change the text, descriptions, and market names to fit your specific event. 

### 5. Run Locally
```bash
npm install
npm run dev
```

### 6. Deployment (Vercel)
1. Push your repository to GitHub.
2. Go to [Vercel](https://vercel.com/) and import your GitHub repository.
3. Add all the Environment Variables from step 3 into your Vercel project settings.
4. Deploy!

## Managing the Market (Admin)
Once deployed, log in with your `ADMIN_EMAIL`. You will see an "Admin Console" link in the navigation bar. You must enter your `ADMIN_PASSCODE` to execute any system actions.
- **Add Candidates**: Register new participants to the market.
- **Eliminate**: Strike out candidates who are no longer viable.
- **Declare Winner**: This will immediately lock the market, calculate all odds, and distribute payouts to the winning bettors' wallets via the database.
- **Delete**: Permanently remove a candidate from the database if you made a mistake.
