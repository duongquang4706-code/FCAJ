---
title: "Sharing and Feedback"
date: 2026-11-11
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

# Sharing and Feedback

### Thoughts on the FCAJ internship

What I value most is that the program makes you **own the whole lifecycle** of a
product: from securing the account and picking a region, through infrastructure as
code, to fixing a 403 at CloudFront, reading the bill and cleaning up. Before the
internship I could write a Lambda function; afterwards I know what a multi-user
system needs to run and to avoid losing data.

Three lessons stand out:

1. **Read the error before changing code.** An `AccessDenied` that looked like a
   missing IAM permission was actually an SCP on a Free plan account restricting
   the region. Understanding which layer blocks you saves hours.
2. **Cost is part of the design.** A service that costs "only 9 USD/month" (WAF)
   can be larger than everything else combined; enabling it is a technical
   decision, not only a security one.
3. **Infrastructure must be rebuildable.** Moving CloudFront/WAF into
   CloudFormation showed the real value of infrastructure as code: delete it and
   rebuild it without remembering CLI flags.

Mentors and team admins responded quickly, especially when I was blocked by account
policy or needed help with a hard AWS error. The community sessions also widened
my view: from TCBS to attack chains, from Nitro to MCP.

### Satisfaction

| Criterion | Score (1–5) | Note |
|---|---|---|
| Program content and path | 5 | Clear milestones, from basics to a real product |
| Mentor / team admin support | 5 | Fast replies, unblocked quickly |
| Environment and culture | 5 | Open, questions encouraged |
| Hands-on opportunities | 4 | Some services blocked by account policy, needed workarounds |
| Documentation and guidance | 4 | Good, but some parts required reading AWS Docs |
| Duration and schedule | 3 | Quite tight near the end |
| Administrative support | 4 | Fine; the submission process could be clearer |

**Average: 4.3/5.**

### What could be improved

- **Schedule:** the final phase piles up report, blogs and demo. Lock the scope
  earlier and add intermediate report milestones.
- **Account policy:** Free plan/SCP blocks some services and regions. Provide a
  "what is blocked" checklist or a sandbox account for each intern.
- **Earlier cost guidance:** WAF, logs and CloudFront are easy to underestimate; a
  short session on reading invoices and using Budgets in week one would help.
- **Regular technical reviews:** add one or two mid-term code/architecture reviews
  to catch design mistakes early (e.g. a poor DynamoDB key choice).
- **Clearer grading rubric:** give concrete examples for the blog and report so
  interns know what "good" looks like.
- **More team projects:** doing part of the work in a team would better reflect a
  real workplace, especially for coordination and peer review.

### Would I recommend the program to a friend? Why?

**Yes.** Three reasons:

1. **You build something real, not just follow tutorials.** You create the
   account, deploy, debug and pay attention to cost — exactly what employers ask
   about.
2. **Someone unblocks you.** Mentors respond quickly when you hit policy or hard
   AWS errors, instead of leaving you stuck for days.
3. **You finish with something to show.** A working product plus a report, blog
   posts and infrastructure as code — useful for a CV.

What I would tell a friend first: the program requires **strong self-learning**; it
is not a hand-holding course. Expect about 10–15 hours per week and some weeks
spent waiting for CloudFront or untangling account policy. If you like building on
your own and want a real product, it fits well.
