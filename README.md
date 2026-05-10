# When One Key Opens 9,000 Doors
## Architectural Lessons from the Canvas/Instructure Breach

### Executive Summary

This project examines publicly reported information surrounding the Canvas/Instructure breach and discusses how centralized trust models, excessive privilege, and weak tenant isolation can increase breach impact.

The analysis focuses on:
- Blast radius
- OAuth/API trust relationships
- Least privilege
- Tenant isolation
- Monitoring failures
- Governance considerations

> Note: Internal architecture has not been publicly confirmed.

---

# 1. Blast Radius

A single compromised credential or token appears to have enabled broad access across multiple institutions.

This demonstrates the importance of minimizing blast radius in multi-tenant cloud environments.

Attackers reportedly did not need to compromise thousands of institutions individually. Instead, broad access may have been achieved through centralized trust relationships and overprivileged access tokens.

A core principle of secure architecture is containment:
> If one component fails, the damage should remain limited.

---

# 2. Tenant Isolation

Tenant isolation is critical in cloud-based environments serving multiple organisations.

Each institution should ideally operate with isolated access boundaries and independently scoped credentials.

A compromise affecting one tenant should never expose another tenant’s data.

Poor isolation dramatically increases systemic risk in shared infrastructure environments.

---

# 3. OAuth and API Trust Relationships

OAuth itself is not inherently insecure.

However, poor implementation practices can create significant security exposure.

Potential risks include:
- overprivileged access tokens
- excessive API permissions
- long-lived credentials
- shared trust boundaries
- weak token monitoring

API integrations should follow strict least-privilege principles and maintain isolated scopes wherever possible.

---

# 4. Least Privilege

Every integration and API connection should receive minimum permissions only.

Overprivileged tokens increase the potential impact of credential compromise.

Examples of least-privilege controls include:
- scoped access tokens
- role-based access control (RBAC)
- time-limited credentials
- service isolation
- restricted API permissions

Security architecture should assume credentials may eventually be exposed and minimise the resulting damage.

---

# 5. Monitoring and Detection

Large-scale data extraction should trigger anomaly detection systems.

Examples include:
- unusual API request behaviour
- abnormal download volume
- impossible travel activity
- suspicious token usage patterns
- high-frequency access requests

Modern cloud environments require continuous monitoring and behavioural analytics to rapidly identify suspicious activity.

---

# 6. Governance and Accountability

Security failures are not only technical problems.

They also involve:
- governance
- risk management
- architectural decisions
- compliance oversight

Serious incident response investigations typically examine:
- access approval processes
- architecture design decisions
- escalation procedures
- security review practices
- policy enforcement

Strong governance reduces the likelihood of systemic security failures.

---

# 7. Lessons Learned

This incident reinforces several important cybersecurity principles:

- Zero Trust
- Network Segmentation
- Least Privilege
- Tenant Isolation
- Continuous Monitoring
- Defence in Depth

The breach also highlights how cloud convenience can introduce systemic risk when security boundaries are not properly designed.

---

# Disclaimer

This analysis is based solely on publicly reported information and cybersecurity best practices.

Internal infrastructure details have not been publicly verified.

This repository is intended for educational discussion and security learning purposes only.
