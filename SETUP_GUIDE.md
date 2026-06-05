# MailCraft — Complete Setup Guide
## Zero code knowledge needed. Follow step by step.

---

## WHAT YOU'RE BUILDING
A website where people generate cold emails using AI.
- Free users: 3 emails/day
- Pro users: ₹99/month = unlimited
- You earn passively when they upgrade

---

## STEP 1 — Get your free accounts (20 mins)

### A) GitHub (stores your code online, free)
1. Go to https://github.com
2. Click "Sign up" → create account
3. Verify your email

### B) Vercel (hosts your website for free)
1. Go to https://vercel.com
2. Click "Sign up with GitHub" (use the account you just made)
3. That's it — connected automatically

### C) Anthropic API (the AI brain)
1. Go to https://console.anthropic.com
2. Sign up with your email
3. Go to "API Keys" → click "Create Key"
4. COPY that key — looks like: sk-ant-api03-xxxxx...
5. Save it somewhere safe (Notepad is fine)
   ⚠️ You get $5 free credits = ~500 emails for free

### D) Razorpay (collect payments, free account)
1. Go to https://razorpay.com
2. Sign up with your phone number
3. Complete KYC (PAN card + bank account)
4. Go to Settings → API Keys → Generate Key
5. Copy your "Key ID" (starts with rzp_live_...)

---

## STEP 2 — Put your code on GitHub (10 mins)

1. Go to https://github.com/new
2. Repository name: `mailcraft`
3. Set to "Public"
4. Click "Create repository"

5. On the next page, click "uploading an existing file"
6. Drag and drop ALL 4 files from the folder you received:
   - index.html  (goes inside a "public" folder)
   - generate.js  (goes inside an "api" folder)
   - vercel.json
   - package.json

   To create folders on GitHub:
   - Click "Add file" → "Create new file"
   - Type: `public/index.html` → paste the index.html content
   - Type: `api/generate.js` → paste the generate.js content
   - Upload vercel.json and package.json at root level

7. Click "Commit changes" (green button)

---

## STEP 3 — Deploy to Vercel (5 mins)

1. Go to https://vercel.com/dashboard
2. Click "Add New Project"
3. You'll see your GitHub repos — click "Import" next to "mailcraft"
4. Click "Deploy" (don't change any settings)
5. Wait ~1 min — Vercel builds it
6. You'll get a URL like: https://mailcraft-xyz.vercel.app
   🎉 That's your live website!

---

## STEP 4 — Add your secret API key (2 mins)

Your Anthropic key must be kept SECRET — you add it in Vercel, not in the code.

1. In Vercel dashboard → click your project → "Settings"
2. Click "Environment Variables" in the left menu
3. Click "Add New"
   - Name: `ANTHROPIC_API_KEY`
   - Value: paste your sk-ant-api03-xxx key
4. Click "Save"
5. Go back to "Deployments" → click the 3 dots → "Redeploy"

Now the AI works on your live site!

---

## STEP 5 — Custom domain (optional but professional, ~₹800/year)

1. Buy a domain on GoDaddy or Hostinger (e.g. mailcraft.in — ~₹800/yr)
2. In Vercel → Settings → Domains → Add your domain
3. Follow Vercel's instructions to point DNS
4. Done — your site is now at mailcraft.in

Without a custom domain your site still works at mailcraft-xyz.vercel.app

---

## STEP 6 — Add Razorpay payments

In your `public/index.html`, find this line:
```
alert('Payment integration: Add your Razorpay key...');
```

Replace the entire `openRazorpay()` function with:
```javascript
function openRazorpay() {
  var options = {
    key: "rzp_live_YOURKEYHERE",   // ← paste your Key ID
    amount: 9900,                   // ₹99 in paise
    currency: "INR",
    name: "MailCraft Pro",
    description: "Unlimited cold email generator",
    handler: function(response) {
      // payment successful
      localStorage.setItem('mc_pro', 'true');
      alert('Payment successful! You now have unlimited access.');
      location.reload();
    },
    prefill: { email: "" },
    theme: { color: "#c84b2f" }
  };
  var rzp = new Razorpay(options);
  rzp.open();
}
```

Also add this in your HTML `<head>` section:
```html
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>
```

---

## STEP 7 — Submit to free directories (1 hour, big traffic impact)

Submit your tool to ALL of these — they're free and bring thousands of visitors:

| Site | URL | Expected traffic |
|------|-----|-----------------|
| Product Hunt | producthunt.com/posts/new | 500–5000 on launch day |
| There's An AI For That | theresanaiforthat.com/submit | 200–1000/month ongoing |
| Futurepedia | futurepedia.io/submit-tool | 100–500/month |
| AI Tool Trek | aitooltracker.com | 50–200/month |
| TopAI.tools | topai.tools | 50–200/month |
| Toolify.ai | toolify.ai | 100–300/month |
| Hacker News | news.ycombinator.com → "Show HN:" | 1000+ if it goes well |

For Product Hunt, post on a Tuesday or Wednesday at 12:01 AM PST.
Title: "MailCraft — AI cold email generator for freelancers"
Tagline: "Write cold emails that get replies in 30 seconds"

---

## STEP 8 — Track your money

- Razorpay dashboard shows all payments in real-time
- Withdraw to your bank account anytime (instant settlement available)
- At 160 pro users × ₹99 = ₹15,840/month

---

## MONTHLY COSTS BREAKDOWN

| Item | Cost |
|------|------|
| Vercel hosting | ₹0 (free forever for this traffic level) |
| Anthropic API | ~₹0.004 per email generated (Claude Haiku) |
| Razorpay fee | 2% per transaction |
| Domain (optional) | ~₹67/month (₹800/year) |
| **Total fixed cost** | **₹0** |

At 160 paying users: ~800 emails/day × ₹0.004 = ₹3.20/day in API costs
Net profit at 160 users: ₹15,840 − ₹317 (Razorpay) − ₹100 (API) = ~₹15,400/month

---

## TROUBLESHOOTING

**"AI not working" on live site:**
→ Check Environment Variable is set in Vercel → Redeploy

**"CORS error" in browser console:**
→ Your api/generate.js is not being served — check vercel.json is correct

**Razorpay not loading:**
→ Make sure you added the checkout.js script tag in the HTML head

**Need help?**
Ask Claude with: "I'm setting up MailCraft and I'm stuck at Step X, here's the error: ..."

---

## WHERE TO GO FROM HERE

Once you hit 50 users, consider:
1. Adding email capture (Mailchimp free tier) to build a list
2. Adding a referral program — "give a friend 1 week free, get 1 week free"
3. Building a second tool and cross-promoting it to your existing users
4. Adding an annual plan (₹799/year) for better cash flow
