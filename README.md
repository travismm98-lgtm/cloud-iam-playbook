# Cloud IAM Pilot Playbook

A practical guide to planning a 90-day cloud identity and access management pilot.

[Open the live playbook](https://travismm98-lgtm.github.io/cloud-iam-playbook/)

![Desktop preview of the Cloud IAM Pilot Playbook homepage](playbook-screenshot.png)

## Problem and objectives

In the fictional enterprise scenario, email-based access requests lead to rework and make it hard to verify that permissions were removed. The playbook shows managers how to define ownership, standardize access approvals, limit administrative permissions, and gather evidence before expanding a pilot.

## What the playbook covers

- Identity and Access Management (IAM) and Identity Governance and Administration (IGA)
- Role-Based Access Control (RBAC), least privilege, Zero Trust, phishing-resistant MFA, and Privileged Access Management (PAM)
- Joiner, mover, and leaver events, provisioning and deprovisioning, recurring access reviews, logging, and incident response
- Likelihood-and-impact risk assessment, mitigation prioritization, and a browser-based knowledge check

## Proposed 90-day roadmap

| Phase | Work |
| --- | --- |
| Days 1–30 | Inventory accounts and approval handoffs, establish baseline metrics, and define roles and owners. |
| Days 31–60 | Test phishing-resistant MFA, standard roles, temporary elevation, and centralized event visibility. |
| Days 61–90 | Test lifecycle changes and removals, start privileged-access reviews, and assess readiness to expand. |

The five-business-day median for standard requests, same-day removal after validated separation notice, and monthly privileged-access reviews are **proposed targets**, not measured outcomes.

## Frameworks and Microsoft Entra ID applicability

The playbook references [NIST CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29), [SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5), [SP 800-63-4](https://doi.org/10.6028/NIST.SP.800-63-4), and [SP 800-207](https://doi.org/10.6028/NIST.SP.800-207).

The roadmap is vendor-neutral. An optional Entra mapping illustrates possible uses of Conditional Access, authentication strengths, PIM, Lifecycle Workflows, Access Reviews, and sign-in and audit logs. See [Microsoft Entra licensing](https://learn.microsoft.com/en-us/entra/fundamentals/licensing) and [Governance licensing fundamentals](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals).

## Technology and limits

Built with HTML, CSS, vanilla JavaScript, and an SVG favicon for static hosting on GitHub Pages. The knowledge check runs locally in the browser. This is not an access portal, a deployed Azure environment, an official government resource, or a report of production results.

## Author

Developed by Travis Morris. The project originated as an individual graduate cybersecurity capstone at American Military University and was adapted into an independent portfolio resource.
