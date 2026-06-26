# Love Monroe — Setup Guide

## 1. Add your logo files

Drop these two images into the `images/` folder:
- `images/logo-main.png` — the "love Monroe" script logo with unicorn
- `images/logo-monogram.png` — the big "M" monogram with unicorn + heart

The site already references them at those exact paths.

## 2. Add product photos

When you have photos of your earrings, add them to `images/` and update
`index.html`. In the `products` array, change `image: null` to `image: 'images/your-photo.jpg'`.
Then in the `renderProducts()` function, swap the emoji placeholder for an `<img>` tag.

## 3. Stripe — taking payments

### Option A: Stripe Payment Links (easiest, no code)
1. Create a free account at stripe.com
2. Go to **Payment Links** → create a link for each product
3. In `index.html`, find the `products` array and paste the link into `stripePaymentLink`
4. Single-item carts will redirect straight to Stripe's hosted checkout page

### Option B: Full cart checkout (when you're ready to scale)
1. Create a Cloudflare Worker (free tier) at dash.cloudflare.com → Workers
2. The worker receives your cart, calls the Stripe API to create a Checkout Session,
   and returns the session URL
3. Replace the `handleCheckout()` function in index.html with a fetch() to your worker
   Sample worker code is in `worker-sample.js`

## 4. Deploy to Cloudflare Pages (free)

### Connect to GitHub first:
```bash
cd love-monroe
git init
git add .
git commit -m "initial commit"
# Create a new repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/love-monroe.git
git push -u origin main
```

### Then connect Cloudflare Pages:
1. Go to dash.cloudflare.com → **Pages** → Create a project
2. Connect to GitHub → select your `love-monroe` repo
3. Build settings:
   - Framework preset: **None**
   - Build command: *(leave blank)*
   - Build output directory: `/` (or leave as default)
4. Click **Save and Deploy**

Every time you push to GitHub, the site auto-deploys in ~30 seconds.

### Connect your custom domain:
1. In Cloudflare Pages → your project → Custom Domains → Add custom domain
2. Since your domain is already on Cloudflare, it'll auto-configure DNS

## 5. Mailing list

In `handleEmailSignup()`, replace the `alert()` with a fetch() to:
- **Mailchimp** (free up to 500 contacts): use their embedded form API
- **ConvertKit** (great for creators): use their form embed
- **Cloudflare Email Workers**: for a fully serverless option

## 6. Update your social links

In `index.html`, find the `.social-links` section and replace the `href="#"` 
placeholders with your real Instagram, TikTok, and email URLs.
