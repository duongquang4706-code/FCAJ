---
title: "Week 1"
date: 2026-09-14
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

# Week 1: Onboarding & account safety

### Week 1 Objectives:

- Meet the program team, read the rules and set goals for 11 weeks.
- Review cloud concepts and AWS global infrastructure (Region, AZ, Edge).
- Secure the account: MFA, admin user, budget alerts.
- Install the toolchain: AWS CLI v2, SAM CLI, Node 22, Docker.
- Deploy the first hello-world function to AWS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :-- | :-- | :-- | :-- | :-- |
| 1 | **Kickoff & scope** <br> - Read the internship rules, agree on goals and deliverables. <br> - Create the repo and a plan for 11 weeks. | 14/09/2026 | 14/09/2026 | https://aws.amazon.com/what-is-cloud-computing/ |
| 2 | **Cloud & AWS basics** <br> - Region/AZ/Edge and pay-as-you-go model. <br> - Learn the Free plan policy and account SCP. | 15/09/2026 | 15/09/2026 | https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html |
| 3 | **Account security** <br> - Enable root MFA, create an admin user and access key. <br> - Set AWS Budgets alerts at 5 and 20 USD. | 16/09/2026 | 16/09/2026 | https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html |
| 4 | **Toolchain** <br> - Install AWS CLI v2, SAM CLI, Node 22, Docker. <br> - Verify identity and region with sts get-caller-identity. | 17/09/2026 | 17/09/2026 | https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/ |
| 5 | **Hello-world** <br> - Create a minimal SAM template, build and deploy. <br> - Call GET /hello; note the SCP region restriction. | 18/09/2026 | 18/09/2026 | https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/ |

### Week 1 Achievements:

- Account protected with MFA, a dedicated admin user and budget alerts.
- Toolchain working on Windows (AWS CLI, SAM, Node, Docker).
- hello-world deployed; understood why a region was blocked.

---

👉 **Outcome:** The development environment is ready and the account is protected.
