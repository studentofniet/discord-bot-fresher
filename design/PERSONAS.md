# User Personas

## Persona 1: Gaming Esports Admin (Marcus)

**Demographics:**
- Age: 22
- Role: Esports team leader/manager
- Server size: 150-500 members
- Tech comfort: Advanced (uses bots regularly, understands Discord ecosystem)

**Current situation:**
- Manages esports team Discord with multiple staff members
- Staff handle player conflicts, scrim disputes, role assignments
- Currently uses: Manual spreadsheets, Discord messages, gut feeling for decisions
- No data on staff performance

**Pain points:**
- Can't objectively see which staff members are best at handling conflicts
- Staff disputes take time to resolve manually
- No clear metrics for promotions/removals
- Struggles to scale management as team grows
- Can't track response times or handle patterns

**Goals:**
- Automate staff management and conflict tracking
- Make data-driven promotion/removal decisions
- See staff performance instantly
- Scale team from 50 to 500+ members without losing control
- Reduce time spent on administrative tasks (target: save 5 hours/week)

**Success metrics:**
- "I know within 30 seconds which staff member to assign to a conflict"
- "I can see leaderboard and make promotion decisions based on data"
- "Resolution times dropped from 2 days to 2 hours"

**Willingness to pay:**
- $10-15/month (sees it as competitive advantage vs other orgs)
- Will pay more if it directly impacts team performance/revenue

**Alternatives they currently use:**
- Manual spreadsheet tracking (labor intensive)
- Mee6/other generic bots (not specialized for esports)
- Manual message scanning (time consuming)

---

## Persona 2: Professional Server Admin (Jennifer)

**Demographics:**
- Age: 35
- Role: Community/support manager at SaaS startup
- Server size: 500-2000 members
- Tech comfort: Intermediate (uses tools, not power user, prefers simplicity)

**Current situation:**
- Runs Discord for customer support community
- 20-50 support staff handle customer questions/issues daily
- Currently uses: Multiple channels, scattered tickets, no SLA tracking
- Leadership wants proof that support team is effective

**Pain points:**
- Tickets scattered across multiple channels (chaos)
- Can't track response times or resolution quality
- No visibility into individual support staff performance
- Customer complaints about slow response times
- Can't prove ROI of support team to leadership
- No audit trail for compliance/disputes
- Hard to identify bottlenecks in support process

**Goals:**
- Implement professional ticketing system
- Track support quality metrics
- Reduce response time from 12 hours to 2 hours
- Prove support team value to leadership with data
- Ensure GDPR/compliance compliance (audit logs)
- Scale support without losing quality

**Success metrics:**
- "Response time dropped from 12h to 2h"
- "I can show CEO that our support team handles 500+ tickets/month efficiently"
- "Every ticket has clear resolution time tracking"
- "We have audit trail for any customer disputes"

**Willingness to pay:**
- $30-50/month (budget from company, ROI justified)
- Will pay more for enterprise features ($100+/month)

**Alternatives they currently use:**
- Ticket Tool (expensive, over-featured)
- Manual channel management (doesn't scale)
- Spreadsheets (no real-time data)

---

## Persona 3: University Community Manager (Alex)

**Demographics:**
- Age: 27
- Role: CS department Discord admin / TA coordinator
- Server size: 1000-3000 members (students, TAs, professors)
- Tech comfort: Intermediate (uses Discord, learning tech tools)

**Current situation:**
- Runs Discord for Computer Science department
- 200-300 help requests per week from students
- Currently uses: Chaos (questions scattered across channels, TAs overwhelmed)
- Department wants to improve learning outcomes, reduce TA burnout

**Pain points:**
- 200+ help requests weekly, impossible to track
- Can't identify which students are struggling most
- TAs burned out from volume (taking 30+ hours/week on Discord)
- No way to prioritize urgent questions
- Can't track which topics need more teaching
- No audit trail for academic integrity concerns
- Hard to scale support for 1000+ students

**Goals:**
- Automate help request tracking and routing
- Identify struggling students early (intervention opportunity)
- Reduce TA workload (target: 50% less time on basics)
- Improve student learning outcomes
- Create structured help system (vs chaos)
- Track which topics need clarification

**Success metrics:**
- "TAs spend 15 hours/week on Discord (down from 30)"
- "We identified 20 students struggling in Week 3, helped them before midterm"
- "Response time for help requests: 30 mins (vs 6+ hours currently)"
- "Course pass rate improved from 85% to 92%"

**Willingness to pay:**
- $15-25/month (university budget for teaching tools)
- Might be free if it's part of larger deal

**Alternatives they currently use:**
- Piazza (expensive, outdated, not Discord-native)
- Manual Discord management (no structure)
- Email support (doesn't work at scale)

---

## Persona Comparison

| Dimension | Marcus (Gaming) | Jennifer (Professional) | Alex (Educational) |
|-----------|-----------------|------------------------|--------------------|
| **Pain type** | Performance tracking | Support chaos | Student support chaos |
| **Current solution** | Spreadsheets | Manual channels | Chaos + email |
| **Willingness to pay** | $10-15/mo | $30-50/mo | $15-25/mo |
| **Decision speed** | Fast (1-2 days) | Medium (1-2 weeks) | Slow (1-2 months) |
| **Feature priority** | Staff analytics | Ticket system | Ticket system |
| **Switching cost** | Low (easy to try) | High (commitment) | High (compliance) |
| **Expansion potential** | High (esports teams exist) | High (SaaS companies) | Medium (universities) |

---

## How These Personas Influence Bot Design

### For Marcus (Gaming):
- Feature picker: Must include staff_analytics (he cares most)
- Templates: Gaming esports template is PRIMARY
- Pricing: Lower entry point ($10) = higher conversion
- Messaging: "Know your best staff in seconds"

### For Jennifer (Professional):
- Feature picker: Must include ticket_system + activity_logging
- Templates: Professional template is PRIMARY
- Pricing: Higher ($30+) = justified by ROI
- Messaging: "Professional ticketing + compliance in one bot"

### For Alex (Educational):
- Feature picker: Must include ticket_system + staff_analytics
- Templates: Educational template is PRIMARY
- Pricing: Mid-tier ($15-25) = university budget
- Messaging: "Support ticket system built for learning communities"

---

## Initial Launch Priority

**Week 1 targeting: Marcus (Gaming)**
- Fastest decision makers
- Easiest to reach (esports communities)
- Lowest friction to try free
- High word-of-mouth (competitive advantage)

**Week 5 targeting: Jennifer (Professional)**
- Longer sales cycle (worth the wait)
- Higher LTV ($40-50 vs $10-15)
- Better for scaling revenue

**Week 8+ targeting: Alex (Educational)**
- Slowest decision makers (university bureaucracy)
- Long-term revenue (annual budgets)
- Build towards this after gaming + professional validated
