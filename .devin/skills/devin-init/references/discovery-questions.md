# Client Discovery & Grilling Questionnaire
_Trnkey — Phase 1: Discovery & Project Orchestration_

Use this in the discovery / grilling session with a client. Work top to bottom, but follow the conversation — the probes (↳) are there to push past vague answers, and the “Why” line tells you what each answer feeds into. Skip the sections that don't apply to the project type (mobile, AI, e-commerce, content). Keep grilling a topic until there are no open questions left, then move on. Anything the client can't answer becomes an action item, not a gap you build around.


## 1. Business Context & The Problem

_Start here. If the problem is fuzzy, everything downstream is fuzzy._

**1.1  What problem are you trying to solve?**
- Describe it in one sentence.
- What does day-to-day look like today without this?
- What is the problem costing you — time, money, errors, lost customers?
  - ↳ _probe: Walk me through the last time this problem actually hurt you._
  - ↳ _probe: If you do nothing for another year, what happens?_
  - _Why: The problem statement anchors every later decision; a vague problem yields a vague product._

**1.2  How is this handled today?**
- What tools, spreadsheets, or manual steps are in use now?
- What works about the current way?
- What breaks or frustrates people?
  - ↳ _probe: Who does the workaround today, and how long does it take them?_
  - _Why: The existing process is the truest spec — we replace what's painful and keep what works._

**1.3  Why now, and why build custom instead of buying something off the shelf?**
- What triggered this project?
- Have you tried existing products? Why didn't they fit?
  - ↳ _probe: Is there a deadline or event forcing the timing?_
  - _Why: Reveals urgency and whether a custom build is genuinely justified._

**1.4  Who is championing this internally, and who could block it?**
  - _Why: A project with no internal owner stalls; a hidden blocker kills it late._


## 2. Goals & Definition of Success

**2.1  What does success look like?**
- Three months after launch?
- Twelve months after launch?
- What single outcome matters most?
  - ↳ _probe: What number would you most want to move, and by how much?_
  - _Why: Defines the Definition of Done and what the build optimizes for._

**2.2  How will you measure it?**
- What KPIs or metrics?
- Who watches them?
- What is the baseline today?
  - _Why: An unmeasured goal can't be verified at delivery._

**2.3  What is the one thing this MUST do to be worth building?**
  - _Why: Forces the MVP into focus._

**2.4  What would make this project a failure?**
  - _Why: Surfaces hidden constraints and the real risks._


## 3. Users & Roles (Access & Permissions)

**3.1  Who will use the system?**
- List every distinct user type.
- Internal staff, external customers, partners, admins, the public?
- Roughly how many of each at launch, and in year one?
  - ↳ _probe: Any users outside your organization? Any anonymous/public users?_
  - _Why: Drives authentication, tenancy, and scale._

**3.2  What can each role do — and NOT do?**
- For each role: their main tasks.
- What must each role be prevented from seeing or doing?
  - ↳ _probe: Can any role see another user's — or another customer's — data? Should they?_
  - _Why: This is the permissions (RBAC) and data-model spec._

**3.3  How do users get access?**
- Self sign-up, invite-only, or admin-created?
- Email verification required?
- Login with Google / Microsoft / Apple / corporate SSO?
- Approval step before access is granted?
  - _Why: Shapes onboarding and the auth architecture._

**3.4  Are there organizations, teams, or separate tenants?**
- Do users belong to companies or teams?
- Should data be fully isolated per organization (multi-tenant)?
- Can one person belong to more than one organization?
  - ↳ _probe: If Client A logs in, must they be 100% unable to see Client B's data?_
  - _Why: Multi-tenancy is a foundational decision that is expensive to bolt on later._

**3.5  Any hierarchy, delegation, or acting-on-behalf-of?**
- Managers over staff?
- Can admins act on behalf of a user?
- Approval chains?
  - _Why: Affects the permissions model and audit trail._


## 4. Features & Scope

**4.1  List the core features.**
- What are the main things the system does?
- Rank them most-to-least important.
  - ↳ _probe: If we could only ship three features, which three?_
  - _Why: Prioritization defines the MVP and the sprint order._

**4.2  What is in the MVP versus later?**
- What is genuinely needed for launch day?
- What can wait for v2?
- What is explicitly out of scope?
  - _Why: Prevents scope creep and sets the sprint plan._

**4.3  Are there existing products that do part of this well?**
- What do you like about them?
- What do you wish they did differently?
  - ↳ _probe: Can you point to two or three as references?_
  - _Why: Concrete references beat abstract descriptions every time._

**4.4  What is explicitly OUT of scope for this engagement?**
  - _Why: A written out-of-scope list prevents disputes later._


## 5. User Journeys & Workflows

**5.1  Walk me through the primary task, step by step.**
- What triggers it?
- What are the steps, in order?
- What is the end state — how do they know it's done?
  - ↳ _probe: What happens if something goes wrong mid-way? Can they save and resume?_
  - _Why: Journeys become JOURNEY.MD and the automated test scripts._

**5.2  Are there approval or multi-step workflows?**
- Who submits, who reviews, who approves?
- What states does an item move through (draft, submitted, approved, ...)?
- Can steps be skipped or sent back?
  - _Why: Unmapped state machines are a top source of bugs._

**5.3  What are the edge cases and exceptions?**
- Cancellations, refunds, reversals?
- What if a user abandons a process half-done?
- Duplicate submissions or double-clicks?
  - _Why: Edge cases define real-world robustness._

**5.4  When should the system notify someone?**
- Email, SMS, in-app, or push?
- On which events?
- To whom?
  - _Why: Notifications are a feature with real cost and integration needs._


## 6. Data

**6.1  What information does the system store?**
- List the main 'things' (customers, orders, invoices, appointments...).
- How do they relate to each other?
- What is the single most important record?
  - _Why: This is the data model._

**6.2  Where does the data come from?**
- Entered by hand, imported, or pulled from another system?
- Is there existing data to migrate, and in what format (Excel, another database)?
  - ↳ _probe: How much existing data, and how clean is it?_
  - _Why: Data migration is routinely underestimated._

**6.3  How much data, and how fast does it grow?**
- Records today?
- Expected in a year?
- Peak concurrent users?
  - _Why: Drives database and hosting choices._

**6.4  Is any of the data sensitive?**
- Personal, health, financial, payment, or government-ID data?
- Who is allowed to see it?
  - _Why: Sensitive data triggers compliance and security requirements._

**6.5  Import / export and retention needs?**
- Do users need to export (CSV / PDF / Excel)?
- Bulk import?
- Any data retention or deletion rules?
  - _Why: A common requirement that surfaces late if not asked._


## 7. Reports & Analytics

**7.1  What reports do you need?**
- List each report and who reads it.
- How often — live, daily, monthly?
- What decision does each report drive?
  - _Why: Reports shape the data model and the dashboards._

**7.2  Do you need dashboards?**
- Who needs an at-a-glance view?
- What metrics or charts?
- Filterable by date, user, status?
  - _Why: Defines the analytics scope._

**7.3  Export and formatting needs for reports?**
- PDF, Excel, scheduled email?
- Branded or print-ready?
  - _Why: Report formatting is real, often-forgotten work._


## 8. Automations & Business Logic

**8.1  What should happen automatically?**
- Reminders, recurring tasks, scheduled jobs?
- Auto-assignments or escalations?
- Calculations (pricing, tax, totals, scoring)?
  - ↳ _probe: Describe any calculation exactly — what are the inputs and the formula?_
  - _Why: Business rules are where 'obvious' assumptions turn into bugs._

**8.2  Are there rules that change behavior?**
- 'If X then Y' logic?
- Conditional pricing, discounts, tiers?
- Time-based rules (deadlines, expiry)?
  - _Why: Rules must be explicit, not implied._

**8.3  Anything time- or schedule-driven?**
- Recurring billing, reminders, digests?
- Business hours and time zones?
  - _Why: Scheduling and time zones are classic sources of error._


## 9. Integrations & Third-Party Services

**9.1  What existing systems must this connect to?**
- CRM, accounting, ERP, email, calendar, storage?
- Which specific products and versions?
  - ↳ _probe: Do those have an API? Who owns the credentials?_
  - _Why: Integrations carry the most technical risk in a build._

**9.2  Payments?**
- Do you take payments?
- Which provider (Stripe, PayPal, a local gateway)?
- One-time, subscriptions, or invoices?
- Refunds and partial payments?
  - _Why: Payment flows are high-stakes and regulated._

**9.3  Communications?**
- Transactional email — which provider?
- SMS? WhatsApp? Push?
- What is the sender identity / domain?
  - _Why: Deliverability and sender setup need lead time._

**9.4  Authentication / SSO?**
- Google / Microsoft / Apple login?
- Corporate SSO (SAML / OIDC)?
- Is two-factor required?
  - _Why: Auth choices ripple through architecture and security._

**9.5  Any data synchronization between systems?**
- One-way or two-way?
- Real-time or scheduled?
- If two systems disagree, which is the source of truth?
  - _Why: Sync direction and conflict rules must be decided up front._


## 10. Design, Branding & UX

**10.1  Do you have existing branding?**
- Logo, colors, fonts, brand guidelines?
- An existing design system or component library?
- A current site or app the new one should match?
  - ↳ _probe: Can you share the brand assets, or should we propose a design system?_
  - _Why: If none is provided, we choose a best-fit design system; assets change the visual plan._

**10.2  What is the desired look and feel?**
- A few adjectives (clean, bold, playful, corporate, premium)?
- Light, dark, or both?
- Any apps or sites whose design you admire? Any you dislike?
  - _Why: Anchors the visual direction and the mockup._

**10.3  Who are the end users, and in what context do they use it?**
- Tech-savvy or not?
- Desktop, mobile, or tablet — where do they use it?
- Any tough conditions (noisy, gloves, one-handed, accessibility needs)?
  - _Why: Context drives real UX decisions._

**10.4  Accessibility and languages?**
- Any accessibility (WCAG) requirements?
- Multiple languages or right-to-left scripts?
- Regional formats (dates, currency, numbers)?
  - _Why: Internationalization and accessibility are far cheaper designed-in than retrofitted._

**10.5  Responsive and device support?**
- Which screen sizes matter most?
- Any minimum browser or device to support?
- Any offline use?
  - _Why: Defines the responsive design and the testing matrix._


## 11. Platform & Technical

**11.1  What platform(s)?**
- Web app, mobile app, or both?
- A public website plus a private app?
- Any desktop need?
  - _Why: A fundamental scope and stack driver._

**11.2  Any existing technology or constraints?**
- An existing codebase or stack to extend or match?
- Mandated technologies or vendors?
- An existing hosting or cloud account?
  - ↳ _probe: Is there an incumbent system we must live alongside or replace?_
  - _Why: Constraints shape architecture and effort._

**11.3  Hosting and environments?**
- A hosting preference (specific cloud, on-prem)?
- Do you own the domains and DNS?
- Separate staging and production environments?
- Who administers the infrastructure?
  - _Why: The deployment target and access must be arranged early._

**11.4  Performance and scale expectations?**
- How many concurrent users at peak?
- Any speed expectations?
- Seasonal or event spikes?
  - _Why: Sets performance targets and capacity planning._

**11.5  Uptime and reliability expectations?**
- Is downtime costly for you?
- Any uptime target?
- Backup and restore expectations?
  - _Why: Drives how much to invest in infrastructure._

**11.6  Error tracking and monitoring?**
- Should errors be captured centrally (e.g. GlitchTip), or is console/log output enough for now?
- If GlitchTip: which instance (the TrnKey default at `glitchtip.trnkeyai.com`, or another), and does each app/service get its own GlitchTip project?
- Who gets alerted on new errors, and how (e.g. Slack webhook)?
  - _Why: Wiring error tracking in from the start is far cheaper than retrofitting it after launch._


## 12. Mobile-Specific (if a mobile app)

> When this applies: Mobile carries app-store, device, and offline concerns the web does not.

**12.1  iOS, Android, or both?**

**12.2  Is a cross-platform build acceptable, or must it be fully native?**

**12.3  Who owns the Apple and Google developer accounts?**

**12.4  Which device features are needed? (camera, GPS, push, biometrics, Bluetooth, offline)**

**12.5  Must it work offline? If so, what syncs when the device is back online?**


## 13. AI / Automation-Specific (if the product uses AI)

> When this applies: AI features carry accuracy, cost, and privacy trade-offs that must be set explicitly.

**13.1  What should the AI actually do? (summarize, classify, chat, recommend, generate, extract)**

**13.2  What data grounds it (your documents, database, live data), and where does that data live?**

**13.3  How accurate must it be, and what is the cost of a wrong answer?**

**13.4  Is a human in the loop — does a person review AI output before it is used or sent?**

**13.5  Any preference or restriction on the AI provider/model, and what is the cost tolerance per action?**

**13.6  Privacy — may user data and prompts be sent to a third-party model, or must anything stay in-house?**

**13.7  Guardrails — any topics or actions the AI must refuse?**


## 14. E-commerce-Specific (if selling online)

> When this applies: Commerce rules are detailed and error-prone; nail them before building.

**14.1  What is being sold (physical, digital, services, subscriptions), and how large is the catalog?**

**14.2  Which payment providers and currencies?**

**14.3  Shipping, tax, and inventory rules?**

**14.4  Discounts, coupons, bundles, loyalty programs?**

**14.5  Checkout flow — is guest checkout allowed, or is an account required?**

**14.6  Returns and refunds process?**


## 15. Marketing / Content Site-Specific (if a content site)

> When this applies: Content ownership and SEO drive how a marketing site is built.

**15.1  What pages and sections, and roughly how many?**

**15.2  Who edits the content — do you need a CMS? Which one, or headless?**

**15.3  SEO expectations, a blog, a newsletter?**

**15.4  Multilingual?**

**15.5  Which analytics or marketing tools must be embedded? (GA, pixels, chat widgets)**


## 16. Security, Privacy & Compliance

**16.1  What regulations apply?**
- GDPR, HIPAA, PCI-DSS, SOC 2, or local data-protection laws?
  - _Why: Compliance is expensive to retrofit and carries legal risk._

**16.2  What personal or sensitive data is collected, and where may it be stored?**
- Any data-residency requirement (a specific country or region)?
  - _Why: Residency and PII handling shape architecture and hosting._

**16.3  Consent, terms of service, and privacy policy — who provides them?**
  - _Why: These are usually the client's to supply; confirm ownership._

**16.4  Do you need audit logging — a record of who did what, and when?**
  - _Why: Audit trails must be designed in, not added later._

**16.5  Data ownership and IP — who owns the code and the data? Any source-code escrow?**
  - _Why: Ownership terms must be explicit before work starts._

**16.6  Backups and disaster recovery expectations?**
  - _Why: Sets the recovery guarantees we must build toward._

**16.7  Any NDA, contract, or procurement process we must follow?**
  - _Why: Legal and procurement steps can add weeks._


## 17. Commercial

**17.1  What is the budget range for this project?**
  - ↳ _probe: Is it fixed, or a range? Funded now, or pending approval?_
  - _Why: Budget scopes what is realistic; align early rather than late._

**17.2  What is the timeline?**
- Any hard deadline, and what drives it (event, funding, contract, season)?
- Desired launch date?
- Phased, or all at once?
  - _Why: Deadlines change the plan and the staffing._

**17.3  How do you want to structure payment?**
- Milestone-based, monthly, fixed price, or time-and-materials?
- A deposit up front?
  - _Why: Sets clear commercial expectations._

**17.4  Who are the decision-makers and sign-off authorities?**
- Who approves scope, design, and budget?
- Who is our single point of contact?
- Whose approval is required before launch?
  - _Why: Clear sign-off avoids gridlock — and the mockup approval gate needs a named approver._

**17.5  Any procurement or vendor-onboarding requirements?**
- Do we need to be onboarded as a vendor, sign specific terms, or carry insurance?
  - _Why: Procurement can quietly add weeks to a start date._


## 18. Stakeholders, Process & Availability

**18.1  Who is on your side of the project, and what is each person's role?**
  - _Why: Names the people whose input the build depends on._

**18.2  Who is our single point of contact for day-to-day decisions?**
  - _Why: One decision-maker keeps momentum._

**18.3  How available are you for reviews, the mockup approval, and user acceptance testing?**
  - _Why: The mockup approval gate and testing need timely client input; slow feedback stalls delivery._

**18.4  What will you provide, and by when?**
- Content, data, credentials, brand assets, access to existing systems?
  - _Why: Client-provided inputs are the single most common delivery blocker._

**18.5  Preferred communication and cadence?**
- Weekly call, chat, email? Live demos?
  - _Why: Sets expectations for how the engagement runs._


## 19. Constraints, Risks & Assumptions

**19.1  Are there any absolute deal-breakers or non-negotiables?**
  - _Why: A single unspoken deal-breaker can invalidate months of work._

**19.2  Has this been attempted before? What happened?**
  - _Why: Past failures reveal the real hazards._

**19.3  What are you most worried about with this project?**
  - _Why: The client's fear usually points at the biggest risk._

**19.4  What are we assuming that, if wrong, would change everything?**
  - _Why: Naming assumptions early prevents late, costly surprises._

**19.5  Who owns the product and its maintenance after launch?**
  - _Why: Post-launch ownership should be agreed before build, even briefly._

**19.6  Anything we did not ask that we should have?**
  - _Why: Always close open — the client often volunteers the most important thing here._
