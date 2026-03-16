# SmartLead Campaigns

> A Claude Code skill for creating cold email campaigns in SmartLead with A/B tested sequences

## What This Does

Takes a client description and target audience, generates 3 distinct cold email campaigns (each with a different offer), creates multi-step email sequences with A/B testing on the first email, converts bodies to HTML, and deploys everything via the SmartLead API -- including schedule, settings, and sender account assignment.

## Installation

```bash
git clone https://github.com/{{your_name}}-aif/cc-skill-smartlead-campaigns.git ~/.claude/skills/smartlead-campaigns
```

Then invoke with `/smartlead-campaigns` in Claude Code.

## Prerequisites

- Python 3
- `pip install httpx anthropic`

## Required API Keys

| Variable | Purpose |
|----------|---------|
| `SMARTLEAD_API_KEY` | SmartLead API for campaign management |
| `ANTHROPIC_API_KEY` | Claude for generating email copy |

## Usage Examples

```bash
# Create campaigns for a client
/smartlead-campaigns "Acme Corp"

# Create campaigns with specific details
/smartlead-campaigns --client "Acme Corp" --audience "SaaS founders" --offers "Free audit, Live demo, Partnership pilot"

# Create campaigns with custom timezone
/smartlead-campaigns "Acme Corp" --timezone "America/New_York"
```

## License

MIT
