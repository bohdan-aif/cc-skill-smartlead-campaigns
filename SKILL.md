---
name: smartlead-campaigns
description: Create cold email campaigns in SmartLead with A/B tested sequences. Use when the user asks to create email campaigns, set up cold outreach, build email sequences, or launch SmartLead campaigns.
argument-hint: [client-name]
disable-model-invocation: true
---

# SmartLead Campaign Creation

Create three email campaigns in SmartLead based on client description and offers. Each campaign targets a different offer with multi-step sequences and A/B testing on the first email.

## SmartLead API Reference

- **Base URL**: `https://server.smartlead.ai/api/v1`
- **Auth**: `?api_key={SMARTLEAD_API_KEY}` as query parameter
- **Rate limit**: 10 requests per 2 seconds

### Key Endpoints

| Step | Method | Endpoint | Body |
|------|--------|----------|------|
| Create campaign | POST | `/campaigns/create` | `{name, client_id}` |
| Save sequences | POST | `/campaigns/{id}/sequences` | Array of sequence objects |
| Set schedule | POST | `/campaigns/{id}/schedule` | Schedule config |
| Update settings | POST | `/campaigns/{id}/settings` | Settings config |
| Add email accounts | POST | `/campaigns/{id}/email-accounts` | `{email_account_ids: [...]}` |
| Add leads | POST | `/campaigns/{id}/leads` | `{lead_list: [...], settings: {...}}` |
| Start campaign | POST | `/campaigns/{id}/status` | `{status: "START"}` |

## Inputs

Ask the user for any missing information:

| Input | Required | Default |
|-------|----------|---------|
| Client name | Yes | — |
| Client description | Yes | — |
| Target audience | Yes | — |
| Offers (3) | No | Generate from description |
| Social proof | No | — |
| Email account IDs | No | Use default accounts |
| Timezone | No | "America/Chicago" |

If arguments were provided: `$ARGUMENTS`

## Prerequisites

- `SMARTLEAD_API_KEY` — SmartLead API key
- `ANTHROPIC_API_KEY` — for generating email copy

## Process

### Step 1: Validate API Key

Before generating any content, verify the SmartLead API key works:

```python
import httpx, os

SMARTLEAD_API_KEY = os.getenv("SMARTLEAD_API_KEY")
resp = httpx.get(
    "https://server.smartlead.ai/api/v1/campaigns",
    params={"api_key": SMARTLEAD_API_KEY}
)
assert resp.status_code == 200, f"SmartLead API key invalid: {resp.text}"
```

This prevents wasting Claude tokens on email generation if the API key is bad.

### Step 2: Load Campaign Examples (Optional)

If available, read `.tmp/campaign_examples/campaigns.md` for inspiration. These examples demonstrate the personalization + social proof + offer structure that works well.

```python
from pathlib import Path

examples_path = Path.cwd() / ".tmp" / "campaign_examples" / "campaigns.md"
examples = ""
if examples_path.exists():
    examples = examples_path.read_text()
    print(f"Loaded {len(examples)} chars of example content")
```

### Step 3: Generate Offers (if not provided)

If user didn't provide 3 offers, use Claude to generate them from the client description:

```python
import anthropic

client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

prompt = f"""Generate 3 distinct cold email offers for this business:

Business: {client_name}
Description: {client_description}

Each offer should be:
1. Low barrier to entry (free audit, demo, quick call)
2. High perceived value
3. Different from the others (variety of angles)

Output format (one offer per line, no numbering):
Free workflow audit to find automation opportunities
Live demo of our AI system
Revenue share partnership pilot

Generate 3 offers now:"""

response = client.messages.create(
    model="claude-sonnet-4-5-20250929",
    max_tokens=500,
    messages=[{"role": "user", "content": prompt}]
)

text = response.content[0].text.strip()
offers = [line.strip() for line in text.split("\n") if line.strip()][:3]
```

Each offer should be:
- A clear, low-barrier value proposition
- Distinct from the other two
- Testable (different angles: free audit, demo, partnership, etc.)

### Step 4: Generate Email Sequences with Claude

For each of the 3 offers, use Claude Opus with extended thinking to generate email sequences:

```python
offers_text = "\n".join(f"{i+1}. {offer}" for i, offer in enumerate(offers))

prompt = f"""Generate 3 email campaigns for cold outreach. Each campaign targets a DIFFERENT offer.

CLIENT INFO:
- Name: {client_name}
- Description: {client_description}
- Target Audience: {target_audience}
- Social Proof: {social_proof}

OFFERS (one per campaign):
{offers_text}

{f"EXAMPLE EMAILS FOR INSPIRATION (study the tone, structure, and personalization):\n{examples[:8000]}" if examples else ""}

REQUIREMENTS:
1. Each campaign has 3 email steps
2. Step 1 has TWO variants (A/B test) - both should be meaningfully different in approach
3. Steps 2-3 have one variant each (follow-ups)
4. Use these variables: {{{{firstName}}}}, {{{{companyName}}}}, {{{{casualCompanyName}}}}, {{{{sendingAccountFirstName}}}}
5. Structure: personalization hook → social proof → offer → soft CTA
6. Tone: conversational, confident, zero fluff, no em dashes
7. Subject lines: short, lowercase preferred, personal feel
8. Body: 5-10 sentences max, line breaks between paragraphs

OUTPUT FORMAT (valid JSON array):
[
  {{
    "campaign_name": "ClientName | Offer 1 - Brief Description",
    "offer": "Offer 1 full text",
    "sequences": [
      {{
        "seq_number": 1,
        "delay_days": 0,
        "variants": [
          {{"subject": "subject line A", "body": "Email body A..."}},
          {{"subject": "subject line B", "body": "Email body B..."}}
        ]
      }},
      {{
        "seq_number": 2,
        "delay_days": 3,
        "variants": [
          {{"subject": "Re: quick follow up", "body": "Follow up body..."}}
        ]
      }},
      {{
        "seq_number": 3,
        "delay_days": 5,
        "variants": [
          {{"subject": "Re: closing the loop", "body": "Breakup email..."}}
        ]
      }}
    ]
  }},
  ... (2 more campaigns)
]

Generate the 3 campaigns now. Output ONLY the JSON array, no other text."""

response = client.messages.create(
    model="claude-opus-4-5-20251101",
    max_tokens=16000,
    thinking={
        "type": "enabled",
        "budget_tokens": 10000
    },
    messages=[{"role": "user", "content": prompt}]
)

# Extract text content
result_text = ""
for block in response.content:
    if hasattr(block, "text"):
        result_text = block.text
        break

# Parse JSON from response
if "```json" in result_text:
    result_text = result_text.split("```json")[1].split("```")[0]
elif "```" in result_text:
    result_text = result_text.split("```")[1].split("```")[0]

campaigns = json.loads(result_text.strip())
```

### Step 5: Convert Email Bodies to HTML

SmartLead strips plain text outside HTML tags. Convert all email bodies to proper HTML:

```python
def convert_to_html(text: str) -> str:
    """Convert plain text to HTML paragraphs."""
    paragraphs = text.split("\n\n")
    html_parts = []
    for p in paragraphs:
        # Replace single newlines with <br> within paragraphs
        p = p.replace("\n", "<br>")
        if p.strip():
            html_parts.append(f"<p>{p}</p>")
    return "".join(html_parts)

# Apply to all email bodies
for campaign in campaigns:
    for sequence in campaign.get("sequences", []):
        for variant in sequence.get("variants", []):
            if "body" in variant:
                variant["body"] = convert_to_html(variant["body"])
```

### Step 6: Create Campaigns in SmartLead

For each of the 3 campaigns, create in SmartLead via API:

**6a. Create the campaign:**
```python
import time

for i, campaign in enumerate(campaigns):
    # Create campaign
    resp = httpx.post(
        "https://server.smartlead.ai/api/v1/campaigns/create",
        params={"api_key": SMARTLEAD_API_KEY},
        json={"name": campaign["campaign_name"]}
    )
    assert resp.status_code == 200, f"Failed to create campaign: {resp.text}"
    campaign_id = resp.json()["id"]

    print(f"Created campaign {i+1}/3: {campaign['campaign_name']} (ID: {campaign_id})")
    time.sleep(0.2)  # Rate limit protection
```

**6b. Save the email sequence:**
```python
    # Convert campaign sequences to SmartLead format
    # IMPORTANT: Use "seq_variants" (not "variants") for A/B testing
    # Each variant needs: subject, email_body, variant_label (A, B, C)
    sequences = []
    for seq in campaign["sequences"]:
        seq_obj = {
            "seq_number": seq["seq_number"],
            "seq_delay_details": {"delay_in_days": seq["delay_days"]},
            "seq_variants": [
                {
                    "subject": v["subject"],
                    "email_body": v["body"],
                    "variant_label": chr(65 + idx),  # A, B, C...
                }
                for idx, v in enumerate(seq["variants"])
            ]
        }
        sequences.append(seq_obj)

    resp = httpx.post(
        f"https://server.smartlead.ai/api/v1/campaigns/{campaign_id}/sequences",
        params={"api_key": SMARTLEAD_API_KEY},
        json={"sequences": sequences}
    )
    assert resp.status_code == 200, f"Failed to save sequences: {resp.text}"
    time.sleep(0.2)
```

**6c. Set the schedule:**
```python
    resp = httpx.post(
        f"https://server.smartlead.ai/api/v1/campaigns/{campaign_id}/schedule",
        params={"api_key": SMARTLEAD_API_KEY},
        json={
            "timezone": timezone,
            "days_of_the_week": [1, 2, 3, 4, 5],  # Monday-Friday
            "start_hour": "09:00",
            "end_hour": "17:00",
            "min_time_btw_emails": 8,
            "max_new_leads_per_day": 40
        }
    )
    assert resp.status_code == 200, f"Failed to set schedule: {resp.text}"
    time.sleep(0.2)
```

**6d. Update settings:**
```python
    resp = httpx.post(
        f"https://server.smartlead.ai/api/v1/campaigns/{campaign_id}/settings",
        params={"api_key": SMARTLEAD_API_KEY},
        json={
            "stop_lead_settings": "REPLY_TO_AN_EMAIL",
            "track_settings": ["TRACK_EMAIL_OPEN", "TRACK_LINK_CLICK"],
            "unsubscribe_text": None,
            "send_as_plain_text": False
        }
    )
    assert resp.status_code == 200, f"Failed to update settings: {resp.text}"
    time.sleep(0.2)
```

**6e. Assign email accounts** (if provided):
```python
    if email_account_ids:
        resp = httpx.post(
            f"https://server.smartlead.ai/api/v1/campaigns/{campaign_id}/email-accounts",
            params={"api_key": SMARTLEAD_API_KEY},
            json={"email_account_ids": email_account_ids}
        )
        assert resp.status_code == 200, f"Failed to assign accounts: {resp.text}"
        time.sleep(0.2)

    # Store campaign ID and URL
    campaign_url = f"https://app.smartlead.ai/app/email-campaign/{campaign_id}"
    results.append({
        "id": campaign_id,
        "name": campaign["campaign_name"],
        "offer": campaign["offer"],
        "url": campaign_url
    })
```

### Step 7: Output Campaign Results

```python
import json

output = {
    "status": "success",
    "campaigns_created": len(results),
    "campaigns": results
}

print(json.dumps(output, indent=2))

# Also print user-friendly summary
print("\n" + "="*60)
print("CAMPAIGNS CREATED")
print("="*60)
for i, campaign in enumerate(results):
    print(f"\n{i+1}. {campaign['name']}")
    print(f"   Offer: {campaign['offer']}")
    print(f"   URL: {campaign['url']}")
```

## Email Copy Guidelines

### Tone and Structure

**Tone:**
- Conversational, confident, peer-to-peer
- No corporate speak, no hype, no fluff
- Direct "you" language
- Focus on outcomes and ROI
- Zero em dashes (use periods or commas instead)

**Subject Lines:**
- Short (under 50 characters preferred)
- Lowercase or sentence case (not title case)
- Personal feel (like a colleague emailing)
- Avoid spam triggers (FREE, $$, excessive punctuation)

**Email Structure:**
1. **Personalization hook** — Use {{firstName}}, {{companyName}}, or {{casualCompanyName}}
2. **Social proof** — Brief credentials, results, or experience (1-2 sentences)
3. **The offer** — Clear value proposition with low barrier to entry
4. **Soft CTA** — Question or casual invitation (not pushy)

**Length:**
- Email 1: 5-10 sentences max
- Email 2: 3-5 sentences
- Email 3: 2-4 sentences

## Merge Fields

SmartLead supports these dynamic fields:

| Field | Description | Example |
|-------|-------------|---------|
| `{{firstName}}` | Lead's first name | John |
| `{{lastName}}` | Lead's last name | Smith |
| `{{email}}` | Lead's email | john@company.com |
| `{{companyName}}` | Lead's company name | Acme Corporation |
| `{{casualCompanyName}}` | Informal company name | Acme |
| `{{sendingAccountFirstName}}` | Sender's first name | {{YOUR_NAME}} |
| `{{icebreaker}}` | Custom icebreaker field | I saw your recent post about... |

Custom fields can be added via lead import and referenced as `{{customFieldName}}`.

## Campaign Structure

Each campaign has 3 email steps:

### Email 1 (Step 1) — Initial Outreach (A/B Split)

**Delay:** 0 days (sent immediately when lead added)

**Two variants (A/B test):** Both variants target the same offer but use different approaches:
- Variant A: Direct approach (problem → solution → offer)
- Variant B: Social proof approach (results → credibility → offer)

**Structure:**
```
Subject: short, personal

Hi {{firstName}},

[Personalization hook using {{companyName}} or observation]

[Social proof: credentials/results/experience]

[The offer: clear value prop with low barrier]

[Soft CTA: question or casual invitation]

[Signature]
```

**Example Variant A:**
```
Subject: quick thought for {{casualCompanyName}}

Hi {{firstName}},

Saw {{casualCompanyName}} is scaling fast — congrats on the traction.

I help companies like yours automate their sales ops. Built systems that generated $1M+ in pipeline for clients in your space.

Happy to run a free workflow audit for {{casualCompanyName}} — we'll find 3-5 hours/week you can automate. No strings attached.

Worth a quick call?

{{YOUR_NAME}}
```

**Example Variant B:**
```
Subject: automation opportunity

Hi {{firstName}},

We helped three companies in [industry] automate their [process] — average result was 40% faster speed to lead.

I think {{casualCompanyName}} could benefit from the same approach.

Would you be open to a 15-min demo? I can show you exactly how it would work for your team.

Let me know.

{{YOUR_NAME}}
```

### Email 2 (Step 2) — Follow-up

**Delay:** 3 days after Email 1

**One variant:** Brief, friendly bump that references the original email.

**Structure:**
```
Subject: Re: [original subject] or new short subject

Hi {{firstName}},

[Quick bump: "circling back" or "following up"]

[Restate value differently or add new angle]

[Clear CTA]

[Signature]
```

**Example:**
```
Subject: Re: quick thought for {{casualCompanyName}}

{{firstName}} —

Circling back on the workflow audit offer.

Most teams we work with find 5-10 hours/week of automatable work in the first call. Usually pays for itself in a month.

Worth 15 minutes this week?

{{YOUR_NAME}}
```

### Email 3 (Step 3) — Breakup

**Delay:** 5 days after Email 2 (8 days total from Email 1)

**One variant:** Short, direct, last chance framing.

**Structure:**
```
Subject: Re: [earlier subject] or breakup-style subject

{{firstName}} —

[Last chance framing]

[Simple yes/no ask]

[Signature]
```

**Example:**
```
Subject: Re: closing the loop

{{firstName}} —

Last email on this. If you're not interested, all good — I'll stop reaching out.

But if you want to see what we could automate for {{casualCompanyName}}, just reply "yes" and I'll send over some time slots.

Sound good?

{{YOUR_NAME}}
```

## HTML Formatting

SmartLead strips all plain text outside HTML tags. All email bodies must be properly formatted:

**Wrap paragraphs in `<p>` tags:**
```html
<p>Hi {{firstName}},</p>
<p>I saw {{companyName}} is scaling fast. We help companies like yours automate workflows.</p>
<p>Worth a quick call?</p>
<p>{{YOUR_NAME}}</p>
```

**Convert line breaks:**
- Double line breaks → separate `<p>` tags
- Single line breaks → `<br>` tags within paragraphs

**Other formatting:**
- Bold: `<strong>text</strong>`
- Italic: `<em>text</em>`
- Links: `<a href="https://example.com">link text</a>`

**Merge fields remain as-is:**
- `{{firstName}}` and other merge fields do NOT need HTML escaping
- SmartLead processes them after HTML rendering

## Adding Leads (Optional Follow-up)

If the user has leads to add to campaigns:

```python
# Prepare lead data
leads = [
    {
        "first_name": "John",
        "last_name": "Smith",
        "email": "john@company.com",  # required
        "company_name": "Acme Corp",
        "custom_fields": {
            "casualCompanyName": "Acme",
            "icebreaker": "I saw your post about..."
        }
    }
    # ... more leads
]

# Add leads in batches of 100
batch_size = 100
for i in range(0, len(leads), batch_size):
    batch = leads[i:i+batch_size]

    resp = httpx.post(
        f"https://server.smartlead.ai/api/v1/campaigns/{campaign_id}/leads",
        params={"api_key": SMARTLEAD_API_KEY},
        json={
            "lead_list": batch,
            "settings": {
                "ignore_global_block_list": False,
                "ignore_unsubscribe_list": False,
                "ignore_community_bounce_list": False,
                "ignore_duplicate_leads_in_other_campaign": False
            }
        }
    )

    assert resp.status_code == 200, f"Failed to add leads: {resp.text}"
    print(f"Added {len(batch)} leads to campaign {campaign_id}")

    time.sleep(0.2)  # Rate limit protection
```

**Lead requirements:**
- `email` is required
- `first_name` and `last_name` are recommended
- Custom fields go in `custom_fields` object
- Max 100 leads per request

## Error Handling

**Invalid API key:**
- Fail fast before generating email copy
- Check with `GET /campaigns` before Claude generation
- Show helpful error with link to get API key

**Campaign creation fails:**
- Capture full error response
- Show to user with context
- Do not retry automatically

**Sequence save fails:**
- Most common cause: HTML formatting issues
- Check that all content is wrapped in HTML tags
- Retry once after fixing formatting

**Rate limits:**
- SmartLead: 10 requests per 2 seconds
- Add 200ms delay between all API calls
- If rate limited (429), wait 30 seconds and retry once

**Missing offers:**
- Generate 3 automatically from client description
- Use Claude Sonnet (faster, cheaper)
- Fallback to generic offers if generation fails

**HTML conversion errors:**
- Ensure all merge fields preserved
- Test with simple HTML first
- Check for unclosed tags

## Output

Present the user with a JSON summary and user-friendly table:

```json
{
  "status": "success",
  "campaigns_created": 3,
  "campaigns": [
    {
      "id": "abc123",
      "name": "ClientName | Offer 1 - Free Audit",
      "offer": "Free workflow audit to find automation opportunities",
      "url": "https://app.smartlead.ai/app/email-campaign/abc123"
    },
    {
      "id": "def456",
      "name": "ClientName | Offer 2 - Demo",
      "offer": "Live demo of our AI system",
      "url": "https://app.smartlead.ai/app/email-campaign/def456"
    },
    {
      "id": "ghi789",
      "name": "ClientName | Offer 3 - Partnership",
      "offer": "Revenue share partnership pilot",
      "url": "https://app.smartlead.ai/app/email-campaign/ghi789"
    }
  ]
}
```

**User-friendly output:**
```
==============================================================
CAMPAIGNS CREATED
==============================================================

1. ClientName | Offer 1 - Free Audit
   Offer: Free workflow audit to find automation opportunities
   URL: https://app.smartlead.ai/app/email-campaign/abc123

2. ClientName | Offer 2 - Demo
   Offer: Live demo of our AI system
   URL: https://app.smartlead.ai/app/email-campaign/def456

3. ClientName | Offer 3 - Partnership
   Offer: Revenue share partnership pilot
   URL: https://app.smartlead.ai/app/email-campaign/ghi789
==============================================================

Next steps:
1. Review campaigns in SmartLead dashboard
2. Test email rendering and merge fields
3. Add leads to campaigns (use /add-leads skill or API)
4. Assign email accounts if not already done
5. Start campaigns when ready (set status to "START")
```

Show each campaign name, offer, and direct link to SmartLead UI for easy access.

## Default Sender Accounts

Always assign ALL of these email accounts to every campaign:

```python
DEFAULT_SENDER_EMAILS = [
    "{{your_name}}@{{SENDER_DOMAIN_6}}",
    "{{your_name}}@{{SENDER_DOMAIN_7}}",
    "{{your_name}}@{{SENDER_DOMAIN_10}}",
    "{{your_name}}@{{SENDER_DOMAIN_9}}",
    "{{your_name}}s@{{SENDER_DOMAIN_9}}",
    "{{sender}}@{{SENDER_DOMAIN_7}}",
    "{{your_name}}s@{{SENDER_DOMAIN_7}}",
    "{{sender}}@{{SENDER_DOMAIN_9}}",
    "{{your_name}}s@{{SENDER_DOMAIN_6}}",
    "{{your_name}}s@{{SENDER_DOMAIN_10}}",
    "{{sender}}@{{SENDER_DOMAIN_10}}",
    "{{sender}}@{{SENDER_DOMAIN_6}}",
    # ZapMail batch — Feb 2026
    "{{your_name}}@{{SENDER_DOMAIN_1}}",
    "bo@{{SENDER_DOMAIN_1}}",
    "{{your_name}}s@{{SENDER_DOMAIN_1}}",
    "{{your_name}}@{{SENDER_DOMAIN_2}}",
    "bo@{{SENDER_DOMAIN_2}}",
    "{{your_name}}s@{{SENDER_DOMAIN_2}}",
    "{{your_name}}@{{SENDER_DOMAIN_3}}",
    "bo@{{SENDER_DOMAIN_3}}",
    "{{your_name}}s@{{SENDER_DOMAIN_3}}",
    "{{your_name}}@{{SENDER_DOMAIN_4}}",
    "bo@{{SENDER_DOMAIN_4}}",
    "{{your_name}}s@{{SENDER_DOMAIN_4}}",
    "{{your_name}}@{{SENDER_DOMAIN_5}}",
    "bo@{{SENDER_DOMAIN_5}}",
    "{{your_name}}s@{{SENDER_DOMAIN_5}}",
    "{{your_name}}@{{SENDER_DOMAIN_8}}",
    "bo@{{SENDER_DOMAIN_8}}",
    "{{your_name}}s@{{SENDER_DOMAIN_8}}",
]
```

To get their IDs for the API, fetch all email accounts and match by address:

```python
# Get all email accounts from SmartLead
resp = httpx.get(
    "https://server.smartlead.ai/api/v1/email-accounts",
    params={"api_key": SMARTLEAD_API_KEY}
)
all_accounts = resp.json()

# Find IDs for our sender emails
email_account_ids = [
    acc["id"] for acc in all_accounts
    if acc.get("from_email") in DEFAULT_SENDER_EMAILS
]

print(f"Found {len(email_account_ids)} sender accounts")
```

These accounts rotate automatically across leads in SmartLead.
