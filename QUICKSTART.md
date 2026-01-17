# Customer Landing Page Generator - Quick Start

## Prerequisites (One-Time Setup)

**Netlify account** (for deployment):
1. Sign up: https://app.netlify.com/signup (free)
2. Install CLI: `npm install -g netlify-cli`
3. Login: `netlify login`

**Optional but recommended** - Add the skill file to your project:
```
Copy skills/customer-landing-page.md to your working directory
```
This gives Claude the detailed methodology for better, more consistent results.

---

## TL;DR

Tell Claude Code to create a landing page for your customer:

```
Research [Company Name] using web search and their latest investor
presentations. Then create a landing page showcasing how Claude can
help them. Deploy it to Netlify with password protection.
```

Claude will research the company, generate the page, and deploy it.

---

## What You Get

A multi-tab executive landing page with:

| Tab | Content |
|-----|---------|
| **Strategy** | Company metrics, CEO vision, strategic priorities |
| **AI Agents** | 4-6 interactive demo mockups |
| **Claude AI** | Enterprise features for knowledge workers |
| **Claude Code** | Developer productivity showcase |
| **ROI** | Interactive calculator with their numbers |
| **Why Anthropic** | Partnership value proposition |

Plus 1-2 custom tabs based on their major initiatives.

---

## Minimum Input Needed

At minimum, provide:
- **Company name**
- **Industry** (so Claude picks relevant agents)

Nice to have:
- Revenue / employee count
- CEO/CTO names
- Major initiatives you've discussed
- Specific pain points
- Brand colors (hex codes)

---

## Example Prompts

### Minimal
```
Create a customer landing page for Deere & Company
```

### Better
```
Create a landing page for Deere & Company. They're an agricultural
equipment manufacturer with $60B revenue. Focus on precision
agriculture, autonomous equipment, and dealer network optimization.
```

### Best
```
Create a landing page for Deere & Company.

Context:
- $61B revenue, 83K employees
- CEO: John May
- Key initiatives: precision ag, See & Spray, autonomous tractors
- Pain points: dealer technical support, parts documentation
- Brand colors: John Deere green (#367C2B) and yellow (#FFDE00)

Focus the agents on:
1. Dealer Support Agent - answer technical questions
2. Parts Lookup Agent - find compatible parts
3. Precision Ag Advisor - crop recommendations
4. Equipment Diagnostics - troubleshooting
```

---

## Output

```
Landing page created!

URL: https://claudefordeere.netlify.app
Password: Claude2026!

Files created:
- /projects/Deere/index.html
- /projects/Deere/CLAUDE.md
```

---

## Customization After Generation

### Change Colors
Search for `:root {` in index.html and update the CSS variables.

### Add/Remove Tabs
Search for `class="tab"` to find tab buttons, then find corresponding `id="[section-name]"` sections.

### Update Metrics
Search for metric values and update. ROI calculator inputs are in the JavaScript at the bottom.

### Add Agents
Copy an existing agent card and modify. Keep grid layouts even (3x2, 2x2).

---

## Deploy to Different URL

```bash
# Change site name
netlify deploy --dir=/projects/[Customer] --site=[new-name] --prod
```

---

## Common Issues

| Issue | Fix |
|-------|-----|
| Site name taken | Try `claudefor[customer]2` or `[customer]-claude` |
| Colors wrong | Provide hex codes explicitly |
| Old CEO name | Mention current CEO in prompt |
| Generic agents | Describe specific pain points |
| ROI too high/low | Adjust employee counts after generation |

---

## Reference Sites

Look at these for inspiration:
- `claudeforexxon.netlify.app` - Energy, 8 tabs
- `gevernova-claude.netlify.app` - Power generation
- `claudeforchevron.netlify.app` - Oil & gas

---

## Questions?

#claude-code-feedback on Slack
