# What is Security Zone in OCI:

**OCI Security Zone is a preventive security feature in Oracle Cloud Infrastructure that ensures cloud resources follow defined security best practices within a compartment.**

It works with a Security Zone Recipe, which contains a set of security policies. Whenever a user creates or modifies a resource within a Security Zone, OCI checks the requested operation against the configured policies.

If the operation violates any enabled security policy, OCI denies the operation to prevent insecure configurations.

`Interview Answer`

**OCI Security Zone is a preventive security feature that enforces security policies on cloud resources within a compartment. It uses a Security Zone Recipe containing predefined security rules. Whenever a user creates or modifies a resource, OCI validates the operation against these rules. If any security policy is violated, OCI blocks the operation to maintain the security of the environment.**


Remember: Security Zone = Preventive Security + Security Recipe + Policy Enforcement + Automatic Denial of Non-Compliant Operations.**

**In other word OCI Security Zone is a compartment with strict security rules.**

<img width="742" height="552" alt="image" src="https://github.com/user-attachments/assets/67553797-002e-4978-81c3-5c1d2bb09c00" />


# Usage — what people actually use it for:

1. Enforcing production-grade security automatically instead of relying on manual code review
1. Preventing accidental internet exposure — blocks public subnets, public IPs, internet gateways by default
1. Mandating encryption — forces CMK/Vault encryption on Block Volume, Object Storage, boot volumes
1. Compliance-driven workloads — banking, healthcare, government where security policy must be enforced, not just documented

# Requirements:
<img width="832" height="305" alt="image" src="https://github.com/user-attachments/assets/a95282c5-2b67-4f5e-a5ab-a1b58b9e283f" />

# Limitations:

1. One-way restrictive — you cannot loosen rules per-resource; the whole compartment follows the recipe
1. Not retroactive — resources already violating the policy must be fixed/moved before the zone activates
1. Limited service coverage — not every OCI service is Security-Zone-enabled; some newer services aren't covered yet
1. No partial exceptions — you can't whitelist one non-compliant resource inside an otherwise-compliant zone
1. Compartment-level only — can't apply Security Zone rules to individual resources outside a compartment structure

# Steps to create a Security Zone in OCI:
Setting up a Security Zone is a 5-step flow — define what's disallowed (recipe), pick a clean compartment, attach the recipe, let OCI validate, and once active, every future resource creation attempt is checked against those rules automatically — no manual review needed.

1. * **Create a Security Zone Recipe (or use an Oracle-maximum-security default recipe)** — defines which policies will be enforced
1. * **Choose/create the target compartment** — must be dedicated, ideally empty
1. * **Attach the recipe to the compartment** — this activates the Security Zone
1. * **OCI validates compliance** — checks for any existing non-compliant resources
1. * **Zone becomes active** — all future resource creation is now policy-enforced

<img width="832" height="145" alt="image" src="https://github.com/user-attachments/assets/c20cad72-28ef-43be-bc4d-1db73f4d6817" />

<img width="867" height="221" alt="image" src="https://github.com/user-attachments/assets/4a6a415c-f2a3-4007-8846-2042ae05f257" />

# Default nature:



* Resources in a security zone must not be accessible from the public internet by default.
* A compartment and all its subcompartments belong to the same security zone by default — though you can assign a different security zone to a subcompartment if needed.
* Every tenancy has a predefined Maximum Security Recipe — Oracle-managed, curated, and cannot be modified by customers.
* Security Zone rules are enforced regardless of IAM role — even a tenancy admin cannot override a Security Zone policy violation through elevated permissions.
* Cloud Guard must be enabled first — you cannot create Security Zones without Cloud Guard turned on, since Cloud Guard helps detect violations in resources that existed before the zone was created.

<img width="805" height="386" alt="image" src="https://github.com/user-attachments/assets/b9e33570-3adb-4deb-bbcb-c180617dbdc1" />

	