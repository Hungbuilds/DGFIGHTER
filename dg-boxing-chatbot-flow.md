# DG Boxing — AI Chatbot Conversation Flow

## Design principle
The bot's job is narrow on purpose: answer the 4–5 questions Donny answers on repeat, qualify the lead, and hand off to booking. It should never try to sound human or oversell — it should sound like the front desk of a gym that has its act together.

---

## 1. Entry point

```
[Widget opens]
Bot: "Hey! I'm the DG Boxing assistant 🥊
      I can answer questions or get you booked for a free intro class.
      What are you looking for?"

Quick replies: [Kids classes] [Pricing] [What to bring] [Hours] [Book free class]
```

If the user types free text instead of tapping a quick reply, the bot runs basic intent matching against the FAQ set below. If confidence is low, it falls back to:
```
Bot: "I want to get you the right answer — are you asking about
      classes, pricing, or booking a free intro?"
```

---

## 2. FAQ branch (answers, then always re-offers booking)

| Trigger question | Bot answer |
|---|---|
| "Do you have kids classes?" | "Yes — non-contact kids boxing, ages 6–15, grouped by age. Runs Mon–Sat afternoons. Want me to check times for your child's age?" |
| "How much does it cost?" | "Adult membership is $200/mo, unlimited classes, no contract. Kids start around $110/mo depending on age and frequency. First class is always free. Want to book it?" |
| "What should I bring?" | "Just workout clothes and water. We provide gloves and wraps for your first class — no gear needed to start." |
| "What are your hours?" | "Mon–Fri 6:00am–8:30pm, Sat 8:00am–1:00pm, closed Sundays." |
| "Do I need experience?" | "None needed. Most adults start at zero. Donny builds everyone from fundamentals at their own pace." |
| "Is there a free trial?" | "Yes, first class is free, no card required." |

Every answer ends with a soft CTA:
```
Bot: "Want me to get you on the schedule for a free intro class?"
Quick replies: [Yes, book me in] [Not yet, just looking]
```

---

## 3. Lead qualification branch (triggered by "Book free class" or "Yes, book me in")

```
Bot: "Let's get you set up. First — what's your main goal?"
Quick replies: [Fitness] [Self-defense] [Competition] [Signing up my kid]

Bot: "Got it. Have you boxed before, or would this be your first time?"
Quick replies: [First time] [Some experience] [Trained before]

Bot: "What times usually work best for you?"
Quick replies: [Early morning] [Evening] [Weekend]

Bot: "Last thing — what's your name and best email or phone number
      so we can confirm your spot?"
[Name field] [Email or phone field]

Bot: "You're set, {name}! I'm sending your free intro class request
      to the team now — they'll confirm your time within a few hours.
      See you at 764 Alpine Ave 🥊"
```

**Data captured per lead:** name, contact info, goal (fitness / self-defense / competition / kids), experience level, preferred time window, timestamp.

This payload routes to: (a) a notification to Donny/front desk, and (b) the CRM/email tool for the follow-up sequence below.

**Kid-specific fork:** if goal = "Signing up my kid," the bot asks for child's age instead of experience level, and routes to the Kids Program email track.

---

## 4. Booking confirmation branch (if a booking tool like Calendly/Acuity is embedded)

```
Bot: "Here are our open intro slots this week — pick whichever works:"
[Inline calendar picker via Calendly/Acuity embed]

Bot: "Confirmed for {day, time}. You'll get a reminder email/text
      24 hours before. Anything else I can help with before then?"
```

---

## 5. "Not yet, just looking" branch

```
Bot: "No pressure — I'll leave the door open. Want me to send you
      our class schedule and pricing by email so you have it handy?"
Quick replies: [Yes, email it to me] [No thanks]
```

If yes → capture email only → routes into the nurture sequence (Step 6) at a slower cadence, tagged "not-ready."

---

## 6. Follow-up automation (for leads who don't book immediately)

Triggered whenever a lead is captured but does not confirm a class time within 24 hours.

| Send | Timing | Goal | Subject line direction |
|---|---|---|---|
| Email 1 | Immediately | Confirm interest, restate free intro offer, one-click booking link | "Your free intro class is ready when you are" |
| Email 2 | Day 2 | Address the #1 objection for their stated goal (e.g., "nervous about being new" for fitness leads, "is it safe for kids" for parents) | "What your first class actually looks like" |
| Email 3 | Day 5 | Social proof — testimonial matched to their audience segment (adult beginner / parent / competitor) | "Why {gym members} started here" |
| Email 4 | Day 10 | Direct, low-pressure close with urgency (limited class sizes) | "Still thinking about it? Here's your spot" |

Leads tagged "not-ready" get the same sequence stretched to weekly cadence instead of daily/every-few-days.

---

## Escalation rule
Any message containing injury, medical questions, membership cancellation/billing disputes, or anything the bot can't confidently answer routes straight to a human with:
```
Bot: "That's best answered by our team directly — I'm passing this
      to Donny/the front desk and someone will follow up shortly."
```

---

# Supporting deliverables (condensed)

## Sitemap / IA
Single-page site with anchor navigation (matches the homepage mockup):
`Home (Hero) → Social Proof → About/Coach → Programs → Pricing → Schedule/Booking → FAQ → Contact/Map → Footer`
Sticky nav links to each anchor; mobile nav collapses into the sticky header CTA only, since a hamburger menu adds friction on a single-page site where everything is one scroll away.

## Pricing page strategy
- Lead with the **$200/mo Adult Unlimited** tier as the "featured" card — it's the real revenue driver and the most defensible price given Donny's pedigree.
- Kids pricing shown as **"From $110/mo"** rather than "varies" — a floor price removes the vague-pricing objection without locking in a rate card that changes by age/frequency.
- Private coaching stays **"Custom"** with a consult CTA — protects margin on high-touch work and lets Donny price fight-camp packages case by case.
- Every tier repeats the **free intro class** — it's the single lowest-friction conversion point on the whole site and should never be buried.
