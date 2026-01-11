# 🔑 API Keys Setup Guide

This guide will walk you through getting all the API keys needed for this e-commerce application.

---

## 🧡 1. Sanity CMS Setup

### Step 1: Create Account & Project
1. Go to [**Sanity.io**](https://www.sanity.io/sonny?utm_source=youtube&utm_medium=video&utm_content=ai-ecommerce-platform) (use this affiliate link to support the project)
2. Sign up for a free account
3. Click **"Create new project"**
4. Give it a name (e.g., "My E-commerce Store")
5. Choose a dataset name (default is usually "production")

### Step 2: Get Your Project Credentials
1. Go to [**sanity.io/manage**](https://www.sanity.io/manage)
2. Select your project
3. You'll see:
   - **Project ID** (e.g., `abc123xyz`) → Use for `NEXT_PUBLIC_SANITY_PROJECT_ID`
   - **Dataset** name (usually `production`) → Use for `NEXT_PUBLIC_SANITY_DATASET`
   - **Organization ID** → Found in the URL or project settings → Use for `NEXT_PUBLIC_SANITY_ORG_ID`

### Step 3: Create API Token
1. In your Sanity project dashboard, go to **API** → **Tokens**
2. Click **"Add API token"**
3. Name it (e.g., "E-commerce App Token")
4. Set permissions to **Editor** (needed for write operations)
5. Copy the token → Use for `SANITY_API_WRITE_TOKEN`

### Step 4: Configure CORS (Important!)
1. In Sanity dashboard, go to **API** → **CORS origins**
2. Add your local development URL: `http://localhost:3000`
3. For production, add your deployed domain later

---

## 💜 2. Clerk Authentication Setup

### Step 1: Create Account & Application
1. Go to [**Clerk.com**](https://go.clerk.com/uc48FAP) (use this affiliate link)
2. Sign up for a free account
3. Click **"Create Application"**
4. Choose authentication methods (Email, Google, etc.)
5. Select your application

### Step 2: Get Your API Keys
1. Go to [**dashboard.clerk.com**](https://dashboard.clerk.com/)
2. Select your application
3. Go to **API Keys** section
4. You'll see:
   - **Publishable Key** (starts with `pk_test_` or `pk_live_`) → Use for `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
   - **Secret Key** (starts with `sk_test_` or `sk_live_`) → Use for `CLERK_SECRET_KEY`

### Step 3: Configure Allowed Origins
1. In Clerk dashboard, go to **Settings** → **Paths**
2. Add your local development URL: `http://localhost:3000`
3. For production, add your deployed domain later

---

## 💳 3. Stripe Payments Setup

### Step 1: Create Account
1. Go to [**Stripe.com**](https://stripe.com/)
2. Sign up for a free account
3. Complete the onboarding process

### Step 2: Get API Keys
1. Go to [**dashboard.stripe.com/apikeys**](https://dashboard.stripe.com/apikeys)
2. Make sure you're in **Test mode** (toggle in the top right)
3. You'll see:
   - **Secret Key** (starts with `sk_test_...`) → Use for `STRIPE_SECRET_KEY`
   - **Publishable Key** (optional, for client-side if needed)

### Step 3: Set Up Webhooks (For Local Development)
1. Install Stripe CLI:
   ```bash
   # macOS
   brew install stripe/stripe-cli/stripe
   
   # Or download from: https://stripe.com/docs/stripe-cli
   ```

2. Login to Stripe CLI:
   ```bash
   stripe login
   ```

3. Start webhook forwarding:
   ```bash
   stripe listen --forward-to localhost:3000/api/webhooks/stripe
   ```

4. Copy the **webhook signing secret** (starts with `whsec_...`) → Use for `STRIPE_WEBHOOK_SECRET`

### Step 4: Set Up Webhooks (For Production)
1. In Stripe dashboard, go to **Developers** → **Webhooks**
2. Click **"Add endpoint"**
3. Enter your production URL: `https://yourdomain.com/api/webhooks/stripe`
4. Select events: `checkout.session.completed`, `payment_intent.succeeded`
5. Copy the **Signing secret** → Use for `STRIPE_WEBHOOK_SECRET` in production

---

## ⚡ 4. Vercel AI Gateway Setup

### Step 1: Create Vercel Account
1. Go to [**Vercel.com**](https://vercel.com/)
2. Sign up for a free account (GitHub login recommended)

### Step 2: Access AI Gateway
1. In Vercel dashboard, go to **Storage** → **AI Gateway** (or search for "AI Gateway")
2. If you don't see it, you may need to enable it in your account settings

### Step 3: Create API Key
1. In AI Gateway dashboard, click **"Create API Key"**
2. Name it (e.g., "E-commerce AI Assistant")
3. Copy the API key → Use for `AI_GATEWAY_API_KEY`

### Alternative: Direct Provider Keys
If AI Gateway isn't available, you can use direct provider keys:
- **Anthropic (Claude)**: Get from [console.anthropic.com](https://console.anthropic.com/)
- **OpenAI**: Get from [platform.openai.com](https://platform.openai.com/)
- **Cohere**: Get from [cohere.com](https://cohere.com/)

Then update `lib/ai/shopping-agent.ts` to use the direct provider instead of gateway.

---

## 📝 5. Create Your .env.local File

1. Copy the example file:
   ```bash
   cd ecommerce-ai-nextjs-16-sanity-clerk-agentkit-stripe-checkout-vercel-ai-agents
   cp .env.example .env.local
   ```

2. Open `.env.local` and fill in all your keys:

```bash
# Sanity
NEXT_PUBLIC_SANITY_PROJECT_ID=your_project_id_here
NEXT_PUBLIC_SANITY_DATASET=production
NEXT_PUBLIC_SANITY_ORG_ID=your_org_id_here
SANITY_API_WRITE_TOKEN=your_write_token_here

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_your_key_here
CLERK_SECRET_KEY=sk_test_your_key_here

# Stripe
STRIPE_SECRET_KEY=sk_test_your_key_here
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret_here

# Vercel
AI_GATEWAY_API_KEY=your_ai_gateway_key_here
```

3. Save the file

---

## ✅ 6. Verify Your Setup

1. Restart your development server:
   ```bash
   # Stop the current server (Ctrl+C)
   pnpm dev
   ```

2. Check for errors in the console

3. Visit `http://localhost:3000` and test:
   - Homepage loads
   - Products display (if you've imported sample data)
   - Authentication works (sign in/up)
   - AI chat works (if AI Gateway is configured)

---

## 🚨 Troubleshooting

### Sanity Issues
- **"Missing write token"**: Ensure `SANITY_API_WRITE_TOKEN` has Editor permissions
- **CORS errors**: Add `http://localhost:3000` to Sanity CORS origins
- **Types out of sync**: Run `pnpm typegen` after schema changes

### Clerk Issues
- **Middleware not working**: Check that `middleware.ts` is configured correctly
- **User not found**: Ensure `ClerkProvider` wraps your app in `layout.tsx`

### Stripe Issues
- **Webhook signature failed**: Ensure `STRIPE_WEBHOOK_SECRET` matches CLI output
- **Payment succeeded but no order**: Check webhook endpoint and Sanity write permissions

### AI Gateway Issues
- **"Gateway error"**: Verify `AI_GATEWAY_API_KEY` is valid
- **Rate limiting**: Check your Vercel plan limits
- **Wrong model response**: Check model name in `lib/ai/shopping-agent.ts`

---

## 📚 Additional Resources

- [Sanity Documentation](https://www.sanity.io/docs)
- [Clerk Documentation](https://clerk.com/docs)
- [Stripe Documentation](https://stripe.com/docs)
- [Vercel AI Gateway Docs](https://vercel.com/docs/ai-gateway)

---

## 💡 Quick Reference

| Service | Where to Get Keys | Free Tier Available |
|---------|------------------|---------------------|
| **Sanity** | [sanity.io/manage](https://www.sanity.io/manage) | ✅ Yes (generous free tier) |
| **Clerk** | [dashboard.clerk.com](https://dashboard.clerk.com/) | ✅ Yes (10,000 MAU free) |
| **Stripe** | [dashboard.stripe.com/apikeys](https://dashboard.stripe.com/apikeys) | ✅ Yes (test mode) |
| **Vercel AI Gateway** | [vercel.com](https://vercel.com/) | ⚠️ Limited free tier |

---

**Need Help?** Check the main README.md for more detailed troubleshooting steps.
