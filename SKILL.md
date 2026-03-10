---
name: email-placement
description: Analyze HTML email and score the probability of landing in Gmail Promotions tab vs Primary inbox. Use when the user wants to check email deliverability or inbox placement.
argument-hint: [paste HTML or provide file path]
---

Analyze the provided email HTML (given as $ARGUMENTS, or pasted in the conversation) and score its likelihood of landing in Gmail's **Promotions tab** vs **Primary inbox**.

## Scoring

Evaluate each signal below and assign points. Total the Promotions score (higher = more likely Promotions).

### Strong signals (3 pts each)
- [ ] `List-Unsubscribe` header or unsubscribe link present
- [ ] UTM parameters (`utm_source`, `utm_medium`, `utm_campaign`) on links
- [ ] Built with MJML or known ESP framework (look for `mj-column-per-`, MSO conditionals `<!--[if mso`)
- [ ] Multiple CTA buttons (3+)
- [ ] Dedicated event/webinar promotion section with registration links

### Medium signals (2 pts each)
- [ ] 4+ images in the email body
- [ ] Multiple distinct content sections (3+)
- [ ] Company logo in header
- [ ] Company address + social icons in footer
- [ ] Preheader text present (`display:none` hidden div at top)
- [ ] Merge/personalization tags (`{{ first_name }}`, `%FNAME%`, etc.)
- [ ] Google Fonts loaded via external stylesheet
- [ ] Links hosted on known ESP/marketing CDN (sendgrid.net, mailchimp.com, storage.googleapis.com for bulk assets)
- [ ] Multi-product digest structure (covers multiple product areas)

### Weak signals (1 pt each)
- [ ] HTML-heavy layout (nested tables, many inline styles)
- [ ] Image-linked CTAs (clickable banner images)
- [ ] Promotional language ("new", "update", "what's new", "register", "free", "offer")
- [ ] `role="presentation"` on tables (bulk email pattern)
- [ ] `bgcolor` attributes on table cells

## Output format

Provide:

1. **Score summary** — total points, max possible, and a percentage
2. **Placement prediction**:
   - 0–10 pts → 🟢 Likely Primary
   - 11–18 pts → 🟡 Borderline (Promotions likely for many recipients)
   - 19+ pts → 🔴 Very likely Promotions
3. **Top 3 contributing factors** — the signals adding the most weight
4. **Top 3 actionable fixes** — specific changes to reduce the score, with before/after examples where relevant
5. **What's working in your favor** — signals that are absent or neutral

Keep the analysis concise and actionable. Focus on what the sender can actually change.
