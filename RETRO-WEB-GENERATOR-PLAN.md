# Retro Web Generator - Implementation Plan

**Product:** Transform any website into 4 nostalgic styles (GeoCities, MySpace, Neopets, Space Jam)
**Business Model:** $5 one-time payment, instant download
**Target Launch:** 2 weeks

---

## Phase 1: MVP Landing Page (Days 1-3)

### Tech Stack
- **Frontend:** Next.js 14 (App Router)
- **Payments:** Stripe Checkout (you have account)
- **API:** Claude Sonnet 3.5 for transformations
- **Hosting:** Vercel
- **Email:** Resend or SendGrid

### Landing Page Components

**1. Hero Section**
```
[LOGO: Retro Web Generator]

"Turn your boring modern website into
a 1999 GeoCities masterpiece"

[URL Input Field: "Enter your website URL"]
[Preview GeoCities Style - FREE] button
```

**2. Style Preview Grid**
- 4 cards showing before/after examples
- GeoCities, MySpace, Neopets, Space Jam
- Static examples initially
- After free preview, show "Unlock all 4 styles - $5"

**3. How It Works**
- Enter URL → Preview → Pay $5 → Get all 4 styles
- Download HTML + assets ZIP
- Instant email delivery

**4. Pricing**
- Single price: $5
- No tiers, no upsells
- "Download all 4 retro versions instantly"

**5. Examples Section**
- Show 3-4 real transformations
- Before/after split images
- Link to live demos

### Files Structure
```
retro-web-generator/
├── app/
│   ├── page.tsx              # Landing page
│   ├── api/
│   │   ├── preview/route.ts  # Free GeoCities preview
│   │   ├── generate/route.ts # Full generation (post-payment)
│   │   └── webhook/route.ts  # Stripe webhook
├── lib/
│   ├── transformers/
│   │   ├── geocities.ts      # GeoCities transformer
│   │   ├── myspace.ts        # MySpace transformer (TODO)
│   │   ├── neopets.ts        # Neopets transformer (TODO)
│   │   └── spacejam.ts       # Space Jam transformer (TODO)
│   ├── claude.ts             # Claude API wrapper
│   ├── stripe.ts             # Stripe helpers
│   └── email.ts              # Email sending
├── public/
│   ├── examples/             # Static example transformations
│   └── gifs/                 # GIF catalog from geocities-skill
└── .env.local
    ├── STRIPE_SECRET_KEY
    ├── STRIPE_WEBHOOK_SECRET
    ├── ANTHROPIC_API_KEY
    └── RESEND_API_KEY
```

---

## Phase 2: Core Transformer (Days 4-7)

### GeoCities Transformer (Already Built)
- Port from github.com/b1rdmania/geocities-skill
- Use existing GIF catalog
- Table layouts, marquee, hit counters
- Estimated time: 1 day (porting existing work)

### MySpace Transformer (New)
**Key Elements:**
- Profile layout with Top 8 section
- Glitter text generator
- Background music embed (silent by default)
- "About Me", "Comments", "Mood" sections
- Custom cursor trails
- Tiled backgrounds

**Example Structure:**
```html
<table width="100%" cellpadding="0" cellspacing="0" bgcolor="#000000">
  <tr>
    <td width="200" valign="top">
      <!-- Profile sidebar -->
      <div class="myspace-profile">
        <h2 style="font-family: Verdana; color: #00FFFF;">
          [SITE NAME]
        </h2>
        <div class="top-8">
          Top 8:
          [Auto-generate from site pages]
        </div>
      </div>
    </td>
    <td valign="top">
      <!-- Main content -->
      [Transformed page content]
    </td>
  </tr>
</table>
```

**Estimated time:** 2 days

### Neopets Transformer (New)
**Key Elements:**
- Bright cartoon colors (#FF6B9D, #00FFFF, #FFD700)
- Side navigation with sprite icons
- Shop/inventory UI sections
- Point counters
- Mini-game frames
- Rounded corners, bubble text

**Example Structure:**
```html
<div style="background: #00CCFF;">
  <table width="100%" border="2" bordercolor="#FF6B9D">
    <tr>
      <td width="150" bgcolor="#FFD700">
        <!-- Sidebar with "Neopoints" counter -->
        <img src="/neopet-sprite.gif">
        [NP: 1337]
      </td>
      <td bgcolor="#FFFFFF">
        <!-- Main shop/content area -->
      </td>
    </tr>
  </table>
</div>
```

**Estimated time:** 2 days

### Space Jam '96 Transformer (New)
**Key Elements:**
- Black background (#000000)
- Neon text (#00FF00, #FF00FF, #00FFFF)
- Chunky beveled buttons
- Starfield background (animated)
- Sound effects references (silent by default)
- Big header images with bevels

**Example Structure:**
```html
<body bgcolor="#000000" background="/stars.gif">
  <center>
    <img src="/header-chrome.gif" width="800">
    <h1 style="color: #00FF00; font-size: 72px; font-family: Impact;">
      [SITE NAME]
    </h1>
    <table border="0">
      <tr>
        <td><img src="/button-left.gif"></td>
        <td bgcolor="#00FFFF"><b>ENTER SITE</b></td>
        <td><img src="/button-right.gif"></td>
      </tr>
    </table>
  </center>
</body>
```

**Estimated time:** 1 day

---

## Phase 3: Payment Flow (Days 8-9)

### Stripe Integration

**1. Free Preview Flow**
```typescript
// app/api/preview/route.ts
export async function POST(req: Request) {
  const { url } = await req.json();

  // Rate limit: 1 per IP per day
  const ip = req.headers.get('x-forwarded-for');
  const cached = await checkCache(ip);
  if (cached) return cached;

  // Fetch website
  const html = await fetchWebsite(url);

  // Transform with GeoCities only
  const transformed = await transformGeoCities(html);

  // Return thumbnail screenshot
  const screenshot = await generateScreenshot(transformed);

  return { preview: screenshot, message: "Unlock all 4 styles for $5" };
}
```

**2. Stripe Checkout**
```typescript
// app/api/checkout/route.ts
import Stripe from 'stripe';

export async function POST(req: Request) {
  const { url, email } = await req.json();

  const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

  const session = await stripe.checkout.sessions.create({
    payment_method_types: ['card'],
    line_items: [{
      price_data: {
        currency: 'usd',
        product_data: {
          name: 'Retro Web Generator',
          description: 'All 4 nostalgic website transformations',
        },
        unit_amount: 500, // $5.00
      },
      quantity: 1,
    }],
    mode: 'payment',
    success_url: `${process.env.NEXT_PUBLIC_URL}/success?session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: `${process.env.NEXT_PUBLIC_URL}`,
    customer_email: email,
    metadata: {
      url: url,
    },
  });

  return { sessionId: session.id };
}
```

**3. Webhook Handler**
```typescript
// app/api/webhook/route.ts
export async function POST(req: Request) {
  const sig = req.headers.get('stripe-signature')!;
  const body = await req.text();

  const event = stripe.webhooks.constructEvent(
    body,
    sig,
    process.env.STRIPE_WEBHOOK_SECRET!
  );

  if (event.type === 'checkout.session.completed') {
    const session = event.data.object;
    const { url } = session.metadata;
    const email = session.customer_email;

    // Generate all 4 transformations
    await generateAllStyles(url, email);
  }

  return { received: true };
}
```

**4. Generation Queue**
```typescript
// lib/generate.ts
async function generateAllStyles(url: string, email: string) {
  const html = await fetchWebsite(url);

  // Generate all 4 styles in parallel
  const [geocities, myspace, neopets, spacejam] = await Promise.all([
    transformGeoCities(html),
    transformMySpace(html),
    transformNeopets(html),
    transformSpaceJam(html),
  ]);

  // Create ZIP file
  const zip = await createZip({
    'geocities/index.html': geocities,
    'myspace/index.html': myspace,
    'neopets/index.html': neopets,
    'spacejam/index.html': spacejam,
  });

  // Upload to S3 or store temporarily
  const downloadUrl = await uploadZip(zip);

  // Send email with download link
  await sendEmail(email, downloadUrl);
}
```

---

## Phase 4: Email Delivery (Day 10)

### Email Template

**Subject:** Your Retro Websites Are Ready! 🎉

**Body:**
```
Hey!

Your retro website transformations are ready to download:

🌟 GeoCities (1999 vibes)
💫 MySpace (2006 nostalgia)
🎮 Neopets (gaming classic)
🚀 Space Jam '96 (corporate retro)

[Download All 4 Styles]

Your download link expires in 7 days.

Questions? Reply to this email.

Built with love (and terrible web design),
Retro Web Generator
```

### Implementation
- Use Resend (simpler) or SendGrid
- Store ZIPs on Vercel Blob or S3
- Expire download links after 7 days

---

## Phase 5: TikTok Launch (Days 11-14)

### Content Strategy

**Video 1: Hero transformation**
- Show stripe.com → GeoCities version
- 15 seconds, punchy hook
- "I turned Stripe into a 1999 GeoCities site"

**Video 2: MySpace nostalgia**
- Modern portfolio → MySpace profile
- "Remember when profiles looked like this?"

**Video 3: Neopets gaming**
- E-commerce site → Neopets shop
- "Your boring store but make it Neopets"

**Video 4: Space Jam meme**
- Corporate site → Space Jam '96
- "The original Space Jam website is still live..."

**Video 5-10: User submissions**
- Accept user requests via comments
- Transform their sites live

### Remotion Templates

**Transformation Video Template:**
```jsx
// Transform.tsx
export const Transform: React.FC<{url: string, style: string}> = ({url, style}) => {
  const frame = useCurrentFrame();
  const opacity = interpolate(frame, [0, 30], [0, 1]);

  return (
    <AbsoluteFill>
      {/* Before */}
      <div style={{opacity: frame < 60 ? 1 : 0}}>
        <img src={`/screenshots/before-${url}.png`} />
      </div>

      {/* Transition effect */}
      <div style={{opacity: interpolate(frame, [60, 90], [0, 1])}}>
        {/* Glitch/retro transition */}
      </div>

      {/* After */}
      <div style={{opacity: frame > 90 ? 1 : 0}}>
        <img src={`/screenshots/after-${style}-${url}.png`} />
      </div>
    </AbsoluteFill>
  );
};
```

### Posting Schedule
- 3x daily via Postiz
- Cross-post to Instagram Reels, YouTube Shorts
- Add trending audio manually
- Track analytics with Larry-style loop

---

## Phase 6: Analytics & Optimization (Days 15+)

### Metrics to Track
- **Conversion rate:** Free preview → Payment
- **Cost per conversion:** API + Stripe fees
- **Popular styles:** Which transformations people download most
- **Viral coefficient:** How many people share results

### A/B Tests
- Pricing: Test $3, $5, $7
- CTA: "Get All 4 Styles" vs "Download Now" vs "Transform My Site"
- Preview: Free GeoCities only vs all 4 thumbnails
- Examples: Test different before/after pairs

### Optimization Loop
- Weekly review of TikTok performance
- Double down on viral videos
- Iterate on transformation quality based on feedback

---

## Cost Breakdown

### One-Time Setup
- Domain: $12/year (retroweb.generator or similar)
- Vercel Pro: $20/month (for higher limits)
- **Total: ~$32/month**

### Per-Transaction Costs
- Claude API: $0.08
- Screenshot API: $0.01
- Stripe fees: $0.445
- **Total: $0.535 per sale**

### Break-Even
- Need 7 sales/month to cover fixed costs
- Everything after is 89% profit margin

---

## Risk Mitigation

### Technical Risks
**Risk:** Transformations are low quality (AI slop)
- **Mitigation:** Port your existing GeoCities skill first (proven quality)
- Manual QA on first 50 transformations
- Refund guarantee if not satisfied

**Risk:** Website can't be fetched (JS-heavy SPAs)
- **Mitigation:** Use Puppeteer for rendering
- Graceful error handling + refund

**Risk:** Generation takes too long
- **Mitigation:** Queue system (Inngest or BullMQ)
- Set expectations: "Delivered within 5 minutes"

### Business Risks
**Risk:** No one pays $5
- **Mitigation:** EPIK proved people pay for nostalgic generators
- Offer money-back guarantee
- Start with lower price ($3) if needed

**Risk:** Doesn't go viral on TikTok
- **Mitigation:** Quality content matters more than quantity
- Focus on 3-5 REALLY good transformation videos
- Engage with comments, take requests

**Risk:** Competitors copy it
- **Mitigation:** Ship FAST (2 weeks)
- Build quality transformations, not generic
- Your GIF catalog is unique

---

## Success Metrics

### Week 1 (MVP)
- Landing page live
- Stripe checkout working
- 1 transformation (GeoCities) functional
- 10 test conversions

### Week 2 (Launch)
- All 4 transformations live
- 10 TikTok videos posted
- 100 conversions
- $500 revenue

### Month 1 (Growth)
- 1000 conversions
- $5,000 revenue
- Viral video (100k+ views)
- Feature requests from users

---

## Next Steps (What to Build First)

**Day 1:**
1. Create Next.js project
2. Set up Stripe test account
3. Build landing page HTML (no logic yet)
4. Port GeoCities transformer from existing skill

**Day 2:**
1. Implement free preview API
2. Add rate limiting
3. Test GeoCities transformations
4. Deploy to Vercel

**Day 3:**
1. Implement Stripe checkout
2. Set up webhook handler
3. Test end-to-end payment flow
4. Email delivery setup

**Ready to start?** I can begin with Day 1 right now if you want.

---

## File Checklist

- [ ] Landing page (Next.js)
- [ ] GeoCities transformer (port from skill)
- [ ] MySpace transformer
- [ ] Neopets transformer
- [ ] Space Jam transformer
- [ ] Stripe checkout flow
- [ ] Webhook handler
- [ ] Email delivery
- [ ] Screenshot generation
- [ ] ZIP creation
- [ ] 10 Remotion videos
- [ ] TikTok posting schedule
- [ ] Analytics dashboard

**Estimated total time:** 2 weeks (working solo)
**Can be done faster:** 1 week with help or by cutting scope to 2 styles initially
