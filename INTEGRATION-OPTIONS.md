# HubSpot Integration Options

## Why Contact Cleanliness Matters

**Important context for choosing an approach:**

Every property you add to the HubSpot Contact schema exists on **every contact in the system forever** - even if it's empty for 99% of contacts. This matters because:

1. **Schema bloat** - If you add 8 diagnostic fields, every contact (past, present, and future) now has 8 extra empty fields cluttering their record
2. **UI noise** - Sales reps see these empty fields when viewing contacts who never took the diagnostic
3. **Export complexity** - Every CSV export includes these columns
4. **No cleanup path** - Deleting a property later risks data loss and requires careful migration

The architecture goal is **one reusable temp field** (`temp_data_transport_json`) that:
- Gets populated momentarily during form submission
- Gets cleared by the workflow after processing
- Can be reused for future assessments, surveys, etc.

The actual diagnostic data lives in a **Custom Object** associated with the contact - not on the contact itself. Only contacts who complete the diagnostic have an associated assessment object. Clean separation.

**Bottom line:** Avoid Option C (multiple temp fields) unless absolutely necessary. The short-term simplicity creates long-term clutter.

---

## The Architectural Approach (Please Adhere To)

We have an established pattern to solve this problem. Please follow it:

```
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│   React App     │      │  Contact Record │      │  Custom Object  │
│                 │      │                 │      │                 │
│  Packages all   │──────│  1 temp field   │──────│  All diagnostic │
│  data as JSON   │      │  (cleared after │      │  data lives     │
│                 │      │   processing)   │      │  here           │
└─────────────────┘      └─────────────────┘      └─────────────────┘
```

**The pattern:**
1. **One reusable temp field** on contacts: `temp_data_transport_json`
2. **All diagnostic data** stored in a Custom Object (not contact properties)
3. **Workflow clears** the temp field after creating the Custom Object
4. **Association** links the Custom Object to the Contact

**Result:** Contacts stay clean. Only contacts who complete assessments have associated Custom Objects. The temp field is always empty after processing and can be reused for any future form that needs to pass structured data.

The options below are different ways to **implement this pattern** - they all achieve the same clean result (except Option C, which is a fallback that violates the pattern).

---

## The Problem

The architecture calls for submitting diagnostic data as a single JSON field (`temp_data_transport_json`) to keep contact records clean. However, **HubSpot workflows cannot natively parse JSON** to map values into a Custom Object.

This document outlines the options for solving this.

---

## Options Summary

| Option | Contact Fields | External Hosting | HubSpot Tier Required | Complexity |
|--------|---------------|------------------|----------------------|------------|
| A. Operations Hub Pro | 1 temp field | None | Operations Hub Pro | Low |
| B. Serverless Webhook | 1 temp field | Yes (free tier) | Any | Medium |
| C. Multiple Temp Fields | 4+ temp fields | None | Any | Low |
| D. Low-Code Platform | 1 temp field | Make.com/Zapier | Any | Low |

---

## Option A: Operations Hub Pro (Custom Code Action)

Use HubSpot's built-in custom code action to parse JSON directly in the workflow.

### How it works
1. Form submits `email` + `temp_data_transport_json`
2. Workflow triggers on form submission
3. **Custom code action** (JavaScript) parses JSON
4. Workflow creates Custom Object with parsed values
5. Workflow clears temp field

### Pros
- Everything stays inside HubSpot
- No external dependencies
- Native integration, easy to maintain

### Cons
- Requires Operations Hub Pro ($800+/mo)
- May already have it - check account tier

### Effort
- ~2 hours to implement if you have the tier

---

## Option B: Serverless Webhook (Recommended if no Ops Hub Pro)

Deploy a lightweight function to parse JSON and create the Custom Object via HubSpot API.

### How it works
1. Form submits `email` + `temp_data_transport_json`
2. Workflow triggers on form submission
3. Workflow calls **external webhook** with contact data
4. Webhook parses JSON, calls HubSpot API to create Custom Object
5. Webhook clears temp field via API

### Platform Options

| Platform | Free Tier | Setup Time |
|----------|-----------|------------|
| Cloudflare Workers | 100k requests/day | 30 min |
| Vercel Functions | 100k requests/mo | 30 min |
| Netlify Functions | 125k requests/mo | 30 min |
| AWS Lambda | 1M requests/mo | 1 hour |

### Example: Cloudflare Worker

```javascript
export default {
  async fetch(request, env) {
    const data = await request.json();

    // Parse the JSON from temp field
    const diagnosticData = JSON.parse(data.temp_data_transport_json);
    const contactId = data.contact_id;

    // Create Custom Object via HubSpot API
    const response = await fetch(
      'https://api.hubapi.com/crm/v3/objects/profit_stream_assessment',
      {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${env.HUBSPOT_API_KEY}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          properties: {
            assessment_date: diagnosticData.timestamp,
            category: diagnosticData.category,
            archetype: diagnosticData.archetype,
            score_cost: diagnosticData.scores.C,
            score_market: diagnosticData.scores.M,
            score_value: diagnosticData.scores.V,
            score_reactive: diagnosticData.scores.R,
            score_systemic: diagnosticData.scores.S,
            q1_answer: diagnosticData.questions.q1,
            q2_answer: diagnosticData.questions.q2,
            q3_answer: diagnosticData.questions.q3,
            q4_answer: diagnosticData.questions.q4,
            q5_answer: diagnosticData.questions.q5,
            q6_ranking: diagnosticData.questions.q6,
            q7_answer: diagnosticData.questions.q7
          },
          associations: [{
            to: { id: contactId },
            types: [{ associationCategory: 'USER_DEFINED', associationTypeId: 1 }]
          }]
        })
      }
    );

    // Clear temp field on contact
    await fetch(
      `https://api.hubapi.com/crm/v3/objects/contacts/${contactId}`,
      {
        method: 'PATCH',
        headers: {
          'Authorization': `Bearer ${env.HUBSPOT_API_KEY}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          properties: { temp_data_transport_json: '' }
        })
      }
    );

    return new Response(JSON.stringify({ success: true }), { status: 200 });
  }
};
```

### Pros
- Keeps contacts clean (1 temp field)
- Free hosting at low volume
- Full control over logic
- Works with any HubSpot tier

### Cons
- External dependency to maintain
- Requires HubSpot Private App for API key (stored as env variable in hosting platform)
- API key rotation/management is your responsibility
- Need to monitor for failures

### Effort
- ~4 hours to implement and test

---

## Option C: Multiple Temp Fields (Simplest, but pollutes contacts)

Skip JSON parsing entirely by sending multiple structured fields that workflows can map directly.

### How it works
1. Form submits `email` + multiple temp fields
2. Workflow maps fields directly to Custom Object properties
3. Workflow clears all temp fields

### Contact Properties Required

| Property | Type | Example Value |
|----------|------|---------------|
| `temp_category` | Single-line text | `C` |
| `temp_archetype` | Single-line text | `The Cost Guardian` |
| `temp_score_cost` | Number | `12` |
| `temp_score_market` | Number | `8` |
| `temp_score_value` | Number | `6` |
| `temp_score_reactive` | Number | `4` |
| `temp_score_systemic` | Number | `5` |
| `temp_questions_json` | Multi-line text | `{"q1":0,"q2":4,...}` |

### Pros
- No external dependencies
- Works with any HubSpot tier
- Simplest to implement

### Cons
- **8+ temp properties on contact schema** (violates clean contact goal)
- More fields to manage in form and workflow
- Harder to extend for future assessments

### Effort
- ~2 hours to implement

---

## Option D: Low-Code Platform (Make.com / Zapier)

Use a no-code automation platform to handle the JSON parsing.

### How it works
1. Form submits `email` + `temp_data_transport_json`
2. Workflow triggers webhook to Make.com/Zapier
3. Platform parses JSON (built-in JSON module)
4. Platform calls HubSpot API to create Custom Object
5. Platform clears temp field

### Pros
- No coding required
- Visual workflow builder
- Built-in error handling and logging

### Cons
- Monthly cost ($20-50/mo for typical usage)
- Another platform to manage
- Rate limits on lower tiers

### Effort
- ~2 hours to set up

---

## Recommendation

### If you have Operations Hub Pro
**Use Option A** - Keep everything in HubSpot, simplest long-term maintenance.

### If you don't have Operations Hub Pro

**Use Option B (Serverless Webhook)** if:
- You want to keep contacts clean
- You're comfortable with basic JavaScript
- You want a free, scalable solution

**Use Option D (Make.com)** if:
- You prefer no-code
- Budget allows ~$20/mo
- You want fastest implementation

**Use Option C (Multiple Fields)** only if:
- This is a one-off project
- Contact cleanliness isn't a priority
- You need it live immediately with zero external dependencies

---

## Next Steps

1. **Check HubSpot tier** - Do you have Operations Hub Pro?
2. **Choose an option** - Based on constraints above
3. **Update ARCHITECTURE.md** - Document the chosen approach
4. **Implement** - Follow the relevant setup steps

---

## Questions?

Reach out to discuss tradeoffs or get help with implementation.
