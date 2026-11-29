---
title: "Blog 1 - Reading AccessDenied correctly: four permission layers and the Free plan account"
date: 2026-11-26
weight: 1
chapter: false
---

# Blog 1: Reading AccessDenied correctly: four permission layers and the Free plan account

### Post

- **Community:** AWS Study Group VN (Facebook)
- [**Link:** ](https://www.facebook.com/groups/awsstudygroupfcj/posts/2350194485745510)

### Summary

- `AdministratorAccess` can still be denied: SCPs sit above IAM and a deny there wins.
- How to tell an SCP error from an IAM error: the phrase `with an explicit deny in a service control policy`.
- Accounts created after 15/07/2025 use the Free plan: 100 USD credit (+100 USD from activities), up to 6 months, limited services.
- The Free plan puts the account in an AWS-managed organization with a region-restricting SCP; for Vietnam the home region is Sydney.
- A 5-step diagnosis and 3 ways out (work in the allowed region, upgrade to Paid, ask the management account to detach).
- Another trap: AWS Budgets also attaches action-based SCPs that can block `lambda:InvokeFunction`.

### What I learned

- Read the error message before rotating access keys.
- Effective permission is the intersection of IAM, boundary, SCP and resource policy.
- Understanding the Free plan helps pick the region and budget from day one.
