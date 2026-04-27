---
name: ai-real-estate-tools
description: AI toolkit for real estate agents -- generate listing descriptions, comparative market analysis, buyer/seller emails, social media content, and open house materials.
version: 1.0.0
author: ziqi-lydia
tags: [real-estate, listing, marketing, cma, property, agents]
---

# AI Real Estate Tools

The all-in-one AI assistant for real estate agents. Generate compelling listing descriptions, run comparative market analyses, draft client communications, create social media content, and produce open house materials -- all from property data you provide or Sai researches from public listings.

---

## Prerequisites

```javascript
// Connect Google services
await requestApproval({
  reason: "Need Drive access to create listing documents, CMA reports, and marketing materials",
  type: "service_auth",
  payload: { provider: "google", service: "drive" }
})

await requestApproval({
  reason: "Need Gmail access to send property emails to clients",
  type: "service_auth",
  payload: { provider: "google", service: "gmail_write" }
})

await requestApproval({
  reason: "Need Calendar access to schedule open houses and showings",
  type: "service_auth",
  payload: { provider: "google", service: "calendar" }
})
```

---

## Commands

### `/listing` -- Generate Listing Description

**Trigger**: User says "write a listing description", "create MLS description for [address]", "listing copy for [property]".

**Parameters**:
- `address`: Property address (required)
- `details`: Property details (optional -- will research if not provided). Includes: beds, baths, sqft, lot size, year built, features, upgrades.
- `style`: Writing style. Default: "professional". Options: "professional", "luxury", "first-time-buyer", "investor", "family-friendly".
- `platform`: Target platform. Default: "MLS". Options: "MLS" (strict char limit), "Zillow", "Realtor.com", "social-media", "full-brochure".
- `highlights`: Key selling points to emphasize (optional). e.g., "recently renovated kitchen, walkable neighborhood, top school district".

#### Workflow

##### Step 1: Gather Property Data

If user provides details, use them. Otherwise, research the property:

```javascript
// Search for property data on public listing sites
var page = await browser.newtab("https://www.zillow.com/homes/" + encodeURIComponent(address))
await page.wait({ waitTime: 3 })
var snap = await page.snapshot()

// Extract: price, beds, baths, sqft, lot size, year built, 
// property type, HOA, tax history, listing history, photos described
var propertyData = {
  address: "",
  price: "",
  beds: 0,
  baths: 0,
  sqft: 0,
  lotSize: "",
  yearBuilt: 0,
  propertyType: "", // single-family, condo, townhouse
  features: [],
  recentUpgrades: [],
  neighborhood: "",
  schoolDistrict: "",
  walkScore: 0,
  nearbyAmenities: []
}
```

##### Step 2: Research Neighborhood Context

```javascript
// Get neighborhood data for contextual selling points
var neighborhoodPage = await browser.newtab("https://www.walkscore.com/score/" + encodeURIComponent(address))
await neighborhoodPage.wait({ waitTime: 3 })
// Extract: Walk Score, Transit Score, Bike Score, nearby amenities
```

##### Step 3: Generate Description

Write the listing description following real estate copywriting best practices:

**MLS Format** (max 1000 chars):
```
[Opening hook - emotional or value-driven] [Key features - beds/baths/sqft] [Standout upgrades] [Lifestyle/neighborhood benefits] [Call to action]
```

**Structure Guidelines**:
1. **Opening sentence**: Create desire. Lead with the property's #1 selling point.
2. **Property overview**: Beds, baths, sqft -- the essentials buyers filter by.
3. **Room-by-room highlights**: Kitchen, primary suite, living areas -- sensory language.
4. **Outdoor/lifestyle**: Yard, patio, garage, views, community amenities.
5. **Neighborhood**: Schools, parks, dining, commute times, walkability.
6. **Closing CTA**: Urgency + next step.

**Language rules**:
- Use active voice and present tense
- Avoid: "motivated seller", "priced to sell", "won't last long" (overused)
- Include: specific materials (quartz countertops, not "updated kitchen"), measurements, brand names for luxury
- Never exaggerate or misrepresent (MLS compliance)

##### Step 4: Generate Multiple Versions

Produce 3 variations:
1. **MLS/Realtor.com** (1000 chars): Concise, keyword-rich, feature-focused
2. **Zillow/Extended** (3000 chars): Storytelling, lifestyle, neighborhood details
3. **Social Media** (280 chars): Hook + key stat + CTA

---

### `/cma` -- Comparative Market Analysis

**Trigger**: User says "run a CMA", "comp analysis for [address]", "what's this house worth".

**Parameters**:
- `address`: Subject property address (required)
- `radius`: Search radius for comps. Default: "0.5 miles". Options: "0.25", "0.5", "1", "2" miles.
- `timeframe`: How far back to search. Default: "6 months". Options: "3 months", "6 months", "12 months".
- `purpose`: "listing" (for sellers) or "buying" (for buyers). Affects adjustments.

#### Workflow

##### Step 1: Research Subject Property

```javascript
// Get full details of the subject property from Zillow/Redfin
var subjectData = await researchProperty(address)
```

##### Step 2: Find Comparable Properties

```javascript
// Search for recent sales within radius matching criteria:
// - Similar sqft (within 20%)
// - Similar beds/baths (within +/- 1)
// - Similar property type
// - Sold within timeframe
// - Similar lot size (within 30%)
// - Similar year built (within 15 years)

var compPage = await browser.newtab("https://www.redfin.com/neighborhood/...")
// Extract 5-8 comparable sales with:
// - Sale price, sale date
// - Beds, baths, sqft, lot size, year built
// - Days on market
// - Condition notes
```

##### Step 3: Adjustment Analysis

Apply standard CMA adjustments:

| Factor | Adjustment Method |
|---|---|
| Square footage | $/sqft differential |
| Bedrooms | +/- $5,000-15,000 per bedroom |
| Bathrooms | +/- $3,000-10,000 per bathroom |
| Garage | +/- $5,000-20,000 per stall |
| Pool | +/- $10,000-30,000 (market dependent) |
| Lot size | $/sqft for land |
| Condition | +/- 1-5% for superior/inferior |
| Age | +/- $1,000-3,000 per year |

##### Step 4: Price Recommendation

```markdown
## CMA Report: [Address]

### Subject Property
[Key details]

### Comparable Sales (Top 5)
| Comp | Address | Sold Price | Sqft | Beds/Baths | Sold Date | DOM | Adjusted Price |
|---|---|---|---|---|---|---|---|

### Price Analysis
- **Average adjusted comp price**: $X
- **Median adjusted comp price**: $X
- **Price range**: $X - $Y
- **Recommended list price**: $X
- **Price per sqft (market avg)**: $X

### Market Conditions
- Average days on market: X
- Active listings in area: X
- Months of inventory: X (buyer's/seller's/balanced market)
- Price trend (3-month): +/-X%
```

##### Step 5: Export Report

```javascript
// Create professional CMA document
var doc = await google.docs.createDocument({ title: "CMA Report - " + address })
await google.docs.batchUpdate({
  documentId: doc.documentId,
  requests: [{ insertText: { location: { index: 1 }, text: cmaReport } }]
})
```

---

### `/property-email` -- Client Email Generator

**Trigger**: User says "write email to buyer about [property]", "send listing alert", "draft seller update".

**Email Types**:
- **New listing alert**: Matching buyer criteria to new listings
- **Price reduction notice**: Alert buyers about price drops
- **Seller market update**: Weekly market activity summary for sellers
- **Post-showing follow-up**: After showing feedback request
- **Offer status update**: Keeping clients informed during negotiations
- **Just sold announcement**: Marketing email for recent closings

Each template includes personalization based on client relationship context and property details.

---

### `/open-house` -- Open House Materials

**Trigger**: User says "prepare open house materials", "create open house flyer", "sign-in sheet for open house".

Generates:
1. **Property fact sheet** (one-page PDF with key details and features)
2. **Digital sign-in form** (Google Form with name, email, phone, buyer status, pre-approval, agent)
3. **Follow-up email sequence** (day 1: thank you + listing link, day 3: similar listings, day 7: market update)
4. **Social media posts** (Instagram, Facebook event, LinkedIn) with posting schedule

---

### `/social-content` -- Real Estate Social Media Content

**Trigger**: User says "create social media post for [property]", "Instagram post for listing", "real estate content ideas".

**Content types**:
- Just listed / Just sold announcements
- Market update infographics (data from CMA research)
- Neighborhood spotlight
- Home buyer/seller tips
- Agent personal brand content
- Open house promotion

---

## Integration Notes

- All financial data is researched from public sources (Zillow, Redfin, public records)
- CMA reports are estimates and should be reviewed by the agent before presenting to clients
- Listing descriptions must be reviewed for MLS compliance before submission
- Email sending requires explicit approval for each batch
- Social media content is drafted but not auto-posted (copy to platform)
