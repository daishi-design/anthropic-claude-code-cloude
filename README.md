# Customer Landing Page Generator Kit

**For Anthropic Strategic Account Executives**

Generate executive-ready, password-protected landing pages for enterprise customers in minutes using Claude Code.

---

## Quick Start

```
Research [Company Name] using web search and their latest investor
presentations. Then create a landing page showcasing how Claude can
help them. Deploy it to Netlify with password protection.
```

Or with more context:
```
Research NextEra Energy - focus on their renewable energy and grid
modernization initiatives. Create a landing page and deploy to Netlify.
```

### Optional: Add the Skill File
For more consistent, thorough results, copy `skills/customer-landing-page.md` to your working directory. This gives Claude the detailed step-by-step methodology.

---

## What Gets Generated

A polished, multi-tab landing page with:

### Core Tabs (Always Included)
| Tab | Content |
|-----|---------|
| **Strategy** | Company overview, CEO/CTO quotes, key metrics, strategic priorities |
| **AI Agents** | 4-6 interactive agent demos with visual interfaces |
| **Claude AI** | Claude.ai Enterprise features, security, deployment options |
| **Claude Code** | Developer productivity, code demos, engineering value |
| **ROI Calculator** | Interactive business case with customizable inputs |
| **Why Anthropic** | Partnership value, trust & safety, enterprise support |

### Optional Tabs (Based on Customer)
Add 1-2 based on the customer's major initiatives:
- **Digital Transformation** - For companies with major digital/cloud initiatives
- **Sustainability / ESG** - For companies with carbon reduction goals
- **Supply Chain** - For manufacturing/logistics companies
- **Regulatory Compliance** - For heavily regulated industries
- **[Custom Initiative]** - Any major strategic program they're running

---

## How It Works

### Step 1: Research Phase
Claude Code automatically:
1. Searches for recent earnings calls, investor presentations, annual reports
2. Identifies CEO/CTO and their strategic messaging
3. Finds company metrics (revenue, employees, key KPIs)
4. Discovers major initiatives and pain points
5. Maps industry-specific use cases

### Step 2: Content Generation
Based on research, generates:
- Executive messaging aligned to their strategy
- 4-6 relevant AI agent concepts with visual demos
- Industry-specific ROI calculations
- Customized value propositions

### Step 3: Visual Design
Applies customer branding:
- Primary/secondary brand colors (extracted or provided)
- Company logo integration
- Industry-appropriate imagery and icons
- Dark theme with animated backgrounds

### Step 4: Deployment
- Generates single-file HTML (self-contained)
- Deploys to Netlify with password protection
- Provides shareable URL

---

## Page Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  [Company Logo]  AI PARTNERSHIP                             │
│  "Taking on [Industry]'s Toughest Challenges"               │
│  Strategic Partnership with Anthropic                       │
├─────────────────────────────────────────────────────────────┤
│  Strategy │ Agents │ Claude AI │ Claude Code │ ROI │ Why   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Tab Content - Full Width]                                 │
│                                                             │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐                       │
│  │ Metric  │ │ Metric  │ │ Metric  │  Executive Dashboard   │
│  │  Card   │ │  Card   │ │  Card   │                       │
│  └─────────┘ └─────────┘ └─────────┘                       │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                                                     │   │
│  │              Main Content Section                   │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Agent Demo Types

The Agents tab showcases 4-6 interactive demos. Choose based on industry:

### Universal Agents (Work for Any Industry)
| Agent | Description |
|-------|-------------|
| **Document Intelligence** | Analyze contracts, reports, technical docs |
| **Knowledge Assistant** | Query internal knowledge bases |
| **Code Reviewer** | Automated code review and suggestions |
| **Meeting Summarizer** | Extract action items from transcripts |

### Industry-Specific Agents

**Energy / Utilities**
- Grid Optimization Agent
- Predictive Maintenance Agent
- Regulatory Compliance Agent
- Carbon Tracking Agent

**Aerospace / Manufacturing**
- Supply Chain Intelligence Agent
- Quality Control Agent
- Technical Documentation Agent
- Parts Lifecycle Agent

**Oil & Gas**
- Drilling Optimization Agent
- Pipeline Integrity Agent
- HSE Compliance Agent
- Reservoir Analysis Agent

**Retail**
- Customer Support Agent
- Inventory Optimization Agent
- Demand Forecasting Agent
- Store Operations Agent

**Financial Services**
- Risk Analysis Agent
- Compliance Monitoring Agent
- Customer Onboarding Agent
- Fraud Detection Agent

---

## Brand Color Extraction

If you don't know the customer's brand colors, Claude Code will:
1. Search for their brand guidelines
2. Extract colors from their website
3. Use industry-standard fallbacks

### Common Enterprise Brand Colors
```css
/* Energy */
--exxon-red: #ed1c24;
--chevron-blue: #0066b2;
--nextera-green: #00843D;
--ge-vernova-blue: #00A3E0;

/* Aerospace */
--boeing-blue: #0033A0;
--ge-aerospace-blue: #005EB8;
--honeywell-red: #E31937;

/* Tech */
--default-blue: #2563eb;
--default-purple: #7c3aed;
```

---

## ROI Calculator Framework

The ROI tab uses a standard framework customized per customer:

### Input Variables
| Variable | Default | Customizable |
|----------|---------|--------------|
| Number of Developers | 500 | Yes |
| Number of Knowledge Workers | 5,000 | Yes |
| Average Salary | $150,000 | Yes |
| Productivity Gain (Claude Code) | 30% | Yes |
| Productivity Gain (Claude AI) | 20% | Yes |
| Time to Value | 4 weeks | Yes |

### Output Metrics
- **Annual Value**: Total productivity savings
- **Per-User Cost**: Claude pricing at scale
- **Net ROI**: Value minus cost
- **Payback Period**: Weeks to break-even

### Pricing Tiers (Current as of Jan 2026)
| Product | Price | Unit |
|---------|-------|------|
| Claude.ai Enterprise | $60/user/month | Per seat |
| Claude Code | $100/user/month | Per developer |
| API (Sonnet) | $3/$15 per MTok | Input/Output |
| API (Opus) | $15/$75 per MTok | Input/Output |

---

## File Structure

After generation, your project folder will contain:

```
/projects/[CustomerName]/
├── CLAUDE.md                    # Account context for future sessions
├── index.html                   # Main landing page (self-contained)
├── README.md                    # Project overview
└── assets/                      # Any additional assets
    ├── logo.svg                 # Customer logo (if provided)
    └── data/                    # Sample data for demos
```

---

## Deployment

### Prerequisites: Netlify Account Setup

Before deploying, you need a Netlify account:

1. **Sign up for Netlify** (free): https://app.netlify.com/signup
2. **Install Netlify CLI**: `npm install -g netlify-cli`
3. **Authenticate CLI**: `netlify login` (opens browser to authorize)
4. **Verify**: `netlify status` (should show your account)

### Deploying Your Landing Page

Once you have a Netlify account, tell Claude Code:

```
Deploy this landing page to Netlify with password protection
```

Claude will:
1. Create a new Netlify site (if needed)
2. Deploy the files
3. Set password protection
4. Return the URL and password

### Manual Deployment (if needed)
```bash
# Create site
netlify sites:create --name claudefor[customer]

# Deploy
netlify deploy --dir=/projects/[CustomerName] --site=claudefor[customer] --prod

# Set password (write JSON to file first to handle special characters)
echo '{"site_id": "[site-id]", "body": {"password": "Claude2026!"}}' > /tmp/pw.json
netlify api updateSite --data "$(cat /tmp/pw.json)"
```

### Naming Convention
- Site name: `claudefor[customer].netlify.app`
- Example: `claudeforexxon.netlify.app`, `claudeforboeing.netlify.app`

### Password Convention
- Default: `Claude2026!`
- Or customer-specific if requested

---

## Quality Checklist

Before sharing with customers, verify:

- [ ] Company name spelled correctly throughout
- [ ] Metrics are accurate and sourced
- [ ] CEO/CTO names are current
- [ ] Brand colors match company guidelines
- [ ] All tabs load and animate correctly
- [ ] ROI calculator functions properly
- [ ] Agent demos are interactive
- [ ] Mobile responsive (test on tablet)
- [ ] No placeholder text remaining
- [ ] Password protection enabled

---

## Examples

| Customer | URL | Notes |
|----------|-----|-------|
| ExxonMobil | claudeforexxon.netlify.app | 8 tabs, Digital Backbone + Low Carbon |
| GE Vernova | gevernova-claude.netlify.app | Energy focus, NERC CIP |
| Chevron | claudeforchevron.netlify.app | Oil & gas focus |

---

## Tips for Best Results

### Research Quality
- More context = better output
- Provide recent earnings call highlights if available
- Mention specific initiatives or pain points you've heard

### Customization
- Add customer-specific tabs for major initiatives
- Tailor agent demos to problems they've mentioned
- Use their actual metrics in ROI calculations

### Iteration
- First draft is usually 80% there
- Review with customer context in mind
- Refine messaging based on stakeholder feedback

---

## Troubleshooting

### "Page looks generic"
→ Provide more customer context or run additional research

### "Colors don't match brand"
→ Provide hex codes or link to brand guidelines

### "ROI numbers seem off"
→ Adjust input assumptions based on customer size

### "Netlify deploy fails"
→ Check site name availability, ensure logged in

---

## Contributing

Found a pattern that works well? Add it to:
- `/templates/` - Reusable HTML snippets
- `/examples/` - Reference implementations
- This README - Tips and best practices

---

## Support

Questions? Reach out in #claude-code-feedback on Slack.

Built with Claude Code by Dan Hartman, Strategic Accounts
