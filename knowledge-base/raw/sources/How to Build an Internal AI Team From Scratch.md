---
title: "How to Build an Internal AI Team From Scratch"
source: "https://x.com/joshcons0/status/2128205536097103969"
author:
  - "[[@joshcons0]]"
published: 2026-12-03
created: 2026-12-05
description: "We've been speaking with a number of upper-mid-market and enterprise businesses about how they're approaching AI transformation. Something w..."
tags:
  - "clippings"
---
![Image](https://pbs.twimg.com/media/HYjjwqOXwAAqH9J?format=jpg&name=large)

We've been speaking with a number of upper-mid-market and enterprise businesses about how they're approaching AI transformation. Something we've observed is that, as these initiatives gain momentum internally, many organizations would prefer to build and retain at least some of the engineering capabilities in-house.

But building an internal AI team is a fundamentally different exercise from building a traditional software engineering or IT department.

Who do you hire first? Where should the team sit within the organization? How should its performance be measured? How do you allocate its engineering capacity across competing business units? And when does it make sense to bring in external resources?

Here's how we'd approach it:

## 1\. Who do you hire first?

The first hire should be someone who is equally comfortable discussing a departmental P&L with a CFO and discussing systems architecture with a software engineer.

I'd look for a technical operator rather than a pure technologist. Someone capable of running an internal business unit with its own operating budget, allocating engineering resources and being held accountable for the economic value those resources generate.

Consider what this person's responsibilities might look like across different functions of a distribution business:

- **Accounts receivable:** Days sales outstanding, overdue receivables, deduction recovery rates and cash application accuracy.
- **Procurement:** Inventory turnover, stockout rates, purchasing costs and forecast accuracy.
- **Supply chain:** Freight expenditure, expedited shipment frequency, fulfillment rates and landed costs.
- **Sales:** Conversion rates, contribution margin, customer retention and revenue per salesperson.
- **Financial reporting:** Month-end close duration, reconciliation accuracy and reporting timeliness.

The person leading the AI initiative needs to understand how each of these metrics affects the economics of the business, where the opportunities for improvement exist and whether software can meaningfully influence them.

I'd want this person to be able to walk into an unfamiliar department, spend two hours with its leadership and employees, and come away with:

- An understanding of how the department operates.
- A map of its most economically consequential workflows.
- An understanding of the systems and information those workflows depend on.
- An initial assessment of what can be automated or augmented.
- A defensible estimate of the economic opportunity.
- A technical plan for pursuing it.

This is a considerably different profile from someone whose primary competency is building AI applications.

Their responsibility is to determine what should be built, why it should be built, how it should be built and whether the investment ultimately generated its intended return.

## 2\. Give the AI team its own economics

I'd operate the internal AI function with the financial discipline of a standalone business unit.

It should have its own budget, a clear understanding of its fully loaded delivery costs and a ledger of the economic value generated across the organization.

For every deployment, I'd track:

- Engineering and implementation expenditure.
- Recurring infrastructure, inference and maintenance costs.
- The departmental KPI the deployment is intended to influence.
- The baseline performance of that KPI.
- The expected economic improvement.
- The actual improvement attributable to the deployment.
- The time required to realize that improvement.

Suppose the AI team spends $80,000 building and deploying an accounts receivable system that costs $20,000 annually to operate.

The return might materialize through improved deduction recovery, reduced bad debt, lower administrative expenditure or accelerated cash collection.

Each should be accounted for differently. A $2M reduction in outstanding receivables isn't $2M of additional profit. It's a working capital improvement with its own economic implications.

The AI team should be responsible for understanding these distinctions.

I'd have the finance function independently validate the realized value, with the relevant departmental leader sharing accountability for the operational outcome.

The objective is to establish a relationship between every dollar invested in the AI function and the economic performance of the broader organization.

## 3\. Who do you hire next?

Initially, the most efficient organizational structure might consist of just two or three individuals.

- A technical operator leading the initiative.
- A forward-deployed engineer capable of working directly with business functions.
- A systems-oriented engineer focused on integrations, data infrastructure and production reliability.

At this stage, I wouldn't hire dedicated AI researchers, product managers or departmental AI specialists unless the organization's specific requirements justify them.

The priority is to establish the ability to independently discover, underwrite, build and maintain operational systems.

The early engineers need to be comfortable working with legacy ERPs, inconsistent data, undocumented business processes and employees who have never previously participated in a software development initiative.

As the team expands, I'd organize it into small deployment pods.

Each pod would eventually consist of two primary owners:

**A commercial owner:** Responsible for discovery, workflow mapping, economic underwriting, stakeholder management, departmental KPIs and value realization.

**A technical owner:** Responsible for architecture, development, integrations, testing, deployment and ongoing system reliability.

Initially, one exceptional forward-deployed engineer might perform both roles. As the complexity and volume of engagements increase, separating those responsibilities becomes more attractive.

Additional engineers can be allocated to individual pods based on the complexity of their deployments.

I'd resist creating a large centralized team in which discovery, product management, engineering and implementation are entirely separate functions. Every additional handoff creates an opportunity for business context to get lost.

The people building the system should spend time with the people who will depend on it.

## 4\. Where should the team report?

There are three distinct relationships that need to be established.

**(1) The departmental relationship**

On a day-to-day basis, the deployment pod should work directly with the employees performing the relevant workflows and the departmental leader accountable for their performance.

If we're building an accounts receivable system, the engineers need direct access to the people applying payments, investigating deductions and communicating with customers.

The controller can explain what the process is supposed to look like. The employees can show what it actually looks like.

Both are necessary.

**(2) The economic relationship**

The AI function should have an executive sponsor, typically the CFO or COO, responsible for capital allocation, prioritization and evaluating the economic performance of the initiative.

This is the person who determines whether allocating another $200,000 toward procurement intelligence is more attractive than allocating it toward financial automation, additional personnel or another business investment.

I'd generally favor having the AI function report into the COO or CFO when its primary mandate is operational transformation.

**(3) The technical relationship**

The CIO, CTO or IT director should retain authority over the organization's technical and security requirements.

This includes infrastructure, access controls, data governance, cybersecurity, integration standards and production deployment requirements.

The AI team shouldn't operate independently of IT, but IT shouldn't necessarily be solely responsible for determining which economic opportunities the team pursues.

Put simply:

- The department owns the operational outcome.
- The CFO or COO owns capital allocation and economic accountability.
- IT owns technical governance and security.
- The AI team owns discovery, implementation and system performance.

Establishing these responsibilities upfront prevents the AI function from becoming either an experimental technology department or an ungoverned collection of internal automation projects.

## 5\. How should engineering capacity be allocated?

Once the organization has established an internal team, one of its most consequential decisions becomes how to allocate that team's finite capacity.

I'd start by building an organization-wide inventory of potential deployments rather than assigning engineers to whichever department is most vocal about wanting AI.

Each opportunity should be evaluated across several dimensions:

- Expected annual economic value.
- Probability of realizing that value.
- Implementation and ongoing operating costs.
- Time to value.
- Operational disruption and financial exposure.
- Data and technical readiness.
- Availability of a departmental owner.
- Infrastructure and components that can be reused elsewhere.

One useful starting point is to calculate the expected net economic value of an opportunity relative to the engineering capacity required to deliver it.

For example, consider three potential deployments:

OpportunityAnnual gross valueProbability of realizationAnnual operating costEngineering weeksFreight auditing$180k85%$20k3Procurement intelligence$500k65%$50k12AR deduction recovery$300k80%$30k6

After adjusting for the probability of realization and subtracting annual operating costs, the expected annual net value per engineering week would be approximately:

- Freight auditing: $44,300.
- Procurement intelligence: $22,900.
- AR deduction recovery: $35,000.

Procurement represents the largest absolute opportunity, but freight auditing may be a more attractive initial allocation of engineering capacity.

This is a simplified prioritization metric. It doesn't account for implementation expenditure beyond engineering time, differences in useful life, deployment dependencies or the timing of cash flows. Those should be incorporated into the broader investment decision.

I'd also look at which deployments make subsequent deployments cheaper.

Building a reliable integration with the ERP for an accounts receivable system might materially reduce the implementation costs of subsequent procurement, financial reporting and inventory management systems.

The team shouldn't necessarily pursue the highest standalone ROI. It should pursue the sequence of investments that maximizes the return on the organization's entire AI portfolio.

## 6\. How much capacity should be reserved for existing systems?

One mistake I'd be particularly conscious of is allocating 100% of engineering capacity toward new deployments.

Every production system introduces an ongoing operational obligation.

Customer document formats change. ERP systems get upgraded. Business rules evolve. Employees identify exceptions that weren't captured during discovery. Models and infrastructure require monitoring.

A reasonable starting allocation for an established internal team might be:

- **60% toward new deployments.**
- **20% toward maintaining and improving existing systems.**
- **15% toward shared infrastructure and reusable components.**
- **5% toward evaluating emerging technologies and experimentation.**

These percentages should evolve alongside the number and complexity of systems in production.

The shared infrastructure allocation is particularly important. Without it, the organization risks building dozens of individually useful systems that are expensive to maintain and difficult to extend.

I'd want each subsequent deployment to benefit from the integrations, data pipelines, evaluation frameworks, permissioning systems and operational knowledge developed through previous deployments.

One of the metrics I'd track over time is the engineering cost of delivering comparable workflows.

If the tenth deployment requires as much foundational engineering work as the first, the team may not be accumulating the technical leverage it should be.

## 7\. When should you bring in external implementation partners?

Building an internal AI function doesn't mean every deployment should be handled internally. I'd make this decision based on four considerations.

**(1) Time to value**

If an internal team has six months of work in its pipeline and a newly identified opportunity could generate $50,000 of economic value every month, waiting for internal capacity to become available carries a meaningful opportunity cost.

An external partner may be economically attractive even if its direct implementation costs are higher.

**(2) Specialized expertise**

An internal team may be exceptionally capable of building finance and operational systems but have limited experience with computer vision, industrial automation or complex supply chain optimization.

It doesn't necessarily make sense to permanently hire specialized engineering talent for capabilities the organization only needs periodically.

**(3) Cross-industry experience**

An internal engineer has deep context on one organization. An external implementation partner may have seen variations of the same operational problem across dozens of businesses.

That experience can be valuable in identifying opportunities, anticipating implementation challenges and avoiding mistakes that an internal team would otherwise have to discover independently.

**(4) Building the internal capability itself**

For organizations starting from zero, an external partner can help establish the initial technical infrastructure, deploy the first few systems, develop internal implementation standards and assist in hiring and training the permanent team.

The external engagement should leave the organization with greater internal capabilities than it had before.

I'd generally retain internally the ownership of the implementation roadmap, business context, data governance, architectural standards and accountability for economic outcomes.

External partners can supplement discovery, engineering capacity and specialized expertise without the organization relinquishing ownership of its transformation.

## 8\. What might this look like over the first 12 months?

Consider a hypothetical $500M distribution business establishing its internal AI function.

**Months 1–3**

Hire the technical operator and one or two engineers. Establish executive sponsorship, technical governance and the economic measurement framework.

Conduct discovery across finance and operations, identify the first portfolio of opportunities and deploy one or two relatively low-disruption systems with measurable economic outcomes.

**Months 4–6**

Expand into additional workflows, establish shared technical infrastructure and begin tracking realized economic value.

Use the initial deployments to determine where the team is constrained: discovery capacity, engineering capacity, data infrastructure or departmental cooperation.

Hire against the demonstrated bottleneck rather than a predetermined organizational chart.

**Months 7–9**

Introduce a second deployment pod if the opportunity pipeline and economics justify it.

Begin pursuing more interconnected workflows that benefit from the infrastructure and operational context established through earlier deployments.

Bring in external resources where specialized expertise or additional capacity would accelerate meaningful returns.

**Months 10–12**

Re-underwrite the remaining opportunity portfolio, review the performance of deployed systems and determine the appropriate budget for the following year.

The decision to expand from three engineers to six or from six to twelve should be supported by the economic returns generated to date and the expected returns on the remaining opportunities.

## 9\. How should you evaluate the performance of the team?

I wouldn't evaluate an internal AI function based on how many agents it has deployed, how many employees are using AI or how many hours its systems have theoretically saved.

I'd evaluate it across five categories:

1. **Economic performance:** Verified financial and operational improvements relative to the fully loaded cost of the function.
2. **Deployment velocity:** The time and engineering resources required to move from opportunity identification to reliable production.
3. **System reliability:** Accuracy, exception rates, production incidents and the ongoing cost of maintaining deployed systems.
4. **Technical leverage:** Whether existing infrastructure and components reduce the cost and complexity of subsequent deployments.
5. **Organizational capability:** Whether departments are becoming better at identifying opportunities, articulating their requirements and incorporating software into their operations.

A team that deploys six reliable systems generating substantial, independently verified economic value is more valuable than a team that deploys 60 agents whose contribution to the business is unclear.

The broader objective of building an internal AI function is to establish a permanent organizational capability for identifying, underwriting and executing technology investments across the business.

If structured correctly, it should become progressively better at understanding the organization, progressively cheaper at deploying software within it and progressively more effective at improving its economic performance. That's the capability I'd be hiring for.