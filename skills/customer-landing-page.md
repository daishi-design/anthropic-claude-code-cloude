# Customer Landing Page Generator

Generate an executive-ready landing page for an enterprise customer.

## Skill Invocation
```
/customer-landing-page [CustomerName]
/customer-landing-page [CustomerName] --focus="[key initiatives]"
```

## Instructions

When this skill is invoked, follow these steps:

### Phase 1: Research (5-10 searches)

1. **Company Basics**
   - Search: "[CustomerName] 2025 annual report investor presentation"
   - Search: "[CustomerName] CEO 2025 strategy"
   - Extract: Revenue, employees, key metrics, strategic priorities

2. **Leadership**
   - Search: "[CustomerName] CEO CTO 2025"
   - Extract: Names, titles, recent quotes about technology/AI

3. **Digital/AI Initiatives**
   - Search: "[CustomerName] digital transformation AI 2025"
   - Search: "[CustomerName] technology strategy cloud"
   - Extract: Major initiatives, technology partnerships, pain points

4. **Industry Context**
   - Search: "[Industry] AI use cases enterprise"
   - Extract: Relevant agent concepts, compliance requirements

5. **Brand Colors**
   - Search: "[CustomerName] brand guidelines colors"
   - Or extract from their website if guidelines not found

### Phase 2: Structure Decision

Based on research, decide on tabs:

**Always Include:**
- Strategy
- AI Agents (4-6 demos)
- Claude AI
- Claude Code
- ROI Calculator
- Why Anthropic

**Add 1-2 If Relevant:**
- Digital Transformation / Digital Backbone (if major cloud/data initiative)
- Sustainability / ESG (if carbon goals prominent)
- Supply Chain (if manufacturing/logistics)
- Regulatory Compliance (if heavily regulated)
- [Custom] (if specific initiative discovered)

### Phase 3: Content Generation

For each section, generate:

**Strategy Tab:**
```
- Hero headline: "Taking on [Industry]'s Toughest Challenges"
- Company overview paragraph (2-3 sentences)
- 4-6 metric cards (revenue, employees, key KPIs)
- CEO quote about innovation/technology
- Strategic priorities list
```

**Agents Tab:**
```
For each agent (4-6 total):
- Agent name and icon
- Problem it solves (1 sentence)
- Interactive demo mockup with:
  - Input area (text or file upload visual)
  - Sample output showing Claude's response
  - Key metrics/results
- "How it works" bullet points
```

**Claude AI Tab:**
```
- Enterprise features grid (security, SSO, admin controls)
- Deployment options (cloud, API, on-prem considerations)
- Use case examples relevant to customer
- Security certifications (SOC2, etc.)
```

**Claude Code Tab:**
```
- Developer productivity stats (30-50% time savings)
- Code demo showing before/after
- IDE integration visuals
- Enterprise features (audit logs, permissions)
```

**ROI Calculator Tab:**
```
- Input sliders for:
  - Number of developers
  - Number of knowledge workers
  - Average salary
  - Productivity assumptions
- Output showing:
  - Annual value
  - Per-user cost
  - Net ROI
  - Payback period
- All interactive with JavaScript
```

**Why Anthropic Tab:**
```
- Trust & Safety positioning
- Enterprise support model
- Partnership value props
- Customer success examples
- Next steps / CTA
```

### Phase 4: Visual Design

Apply this design system:

```css
:root {
    /* Customer brand colors - customize these */
    --brand-primary: #[extracted];
    --brand-secondary: #[extracted];
    --brand-accent: #[extracted];

    /* Dark theme base - keep consistent */
    --dark-base: #0a0d14;
    --dark-elevated: #0f131c;
    --dark-surface: #161b28;
    --dark-border: rgba(255, 255, 255, 0.08);
    --text-primary: #ffffff;
    --text-secondary: rgba(255, 255, 255, 0.7);
    --text-tertiary: rgba(255, 255, 255, 0.5);
}
```

**Visual Elements:**
- Animated grid background (subtle, uses brand color)
- Ambient glow orbs (brand color at 30% opacity)
- Card hover effects with brand color glow
- Smooth tab transitions
- Loading animations for demos

### Phase 5: Generate HTML

Create a single self-contained HTML file with:
- All CSS inline in `<style>` tags
- All JavaScript inline in `<script>` tags
- No external dependencies except Google Fonts
- Mobile responsive design
- Proper meta tags for sharing

Save to: `/Users/dhartman/projects/[CustomerName]/index.html`

### Phase 6: Create Account CLAUDE.md

Generate account context file with:
- Company overview
- Key metrics
- Decision makers
- Use cases
- Messaging guidelines
- Industry terms

Save to: `/Users/dhartman/projects/[CustomerName]/CLAUDE.md`

### Phase 7: Deploy

**Prerequisites Check:**
First, verify the user has Netlify set up:
```bash
netlify status
```

If not authenticated, inform the user:
```
To deploy to Netlify, you'll need to:
1. Sign up at https://app.netlify.com/signup (free)
2. Install CLI: npm install -g netlify-cli
3. Login: netlify login

Let me know when you're ready and I'll deploy the site.
```

**If authenticated, deploy:**
```bash
# Create Netlify site if needed
netlify sites:create --name claudefor[customer] --account-slug [their-account-slug]

# Deploy
netlify deploy --dir=/Users/dhartman/projects/[CustomerName] --site=claudefor[customer] --prod

# Set password - write JSON to temp file to handle special characters
echo '{"site_id": "[site-id]", "body": {"password": "Claude2026!"}}' > /tmp/netlify-pw.json
netlify api updateSite --data "$(cat /tmp/netlify-pw.json)"
```

### Phase 8: Report

Output summary:
```
## [CustomerName] Landing Page Created

**URL**: https://claudefor[customer].netlify.app
**Password**: Claude2026!

### Tabs Generated
1. Strategy - [brief description]
2. Agents - [list of 4-6 agents]
3. ...

### Key Metrics Used
- Revenue: $X
- Employees: X
- [Other KPIs]

### Sources
- [List research sources]

### Next Steps
- Review for accuracy
- Customize agent demos based on customer conversations
- Update ROI inputs with customer-specific data
```

## Quality Standards

Before completing, verify:
- [ ] Company name spelled correctly
- [ ] Current CEO/CTO names (not outdated)
- [ ] Metrics from 2024/2025 (not older)
- [ ] Brand colors reasonably accurate
- [ ] All tabs functional and animated
- [ ] ROI calculator interactive
- [ ] No placeholder text
- [ ] Mobile responsive
- [ ] Password protection enabled

## Example Output

See `/projects/ExxonMobil/index.html` for reference implementation.
