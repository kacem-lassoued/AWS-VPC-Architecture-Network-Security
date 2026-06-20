<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Designing and Securing a Production-Style AWS VPC

**A five-stage networking build: from a blank CIDR block to a fully segmented, access-controlled, connectivity-validated VPC.**

**Author:** Kacem Lassoued
**Contact:** kacem.lass@gmail.com
**Stack:** Amazon VPC · EC2 · Route Tables · Security Groups · Network ACLs · NAT Gateway · AWS CLI

---

## Why this project exists

Most tutorials teach VPC as a checklist: create a VPC, click some subnets, attach a gateway, done. That gets you a network that *works*, but not one you can defend a design decision on.

This build was structured differently. Instead of one pass through the console, I ran the same network through five escalating stages — each one forcing a different layer of the AWS networking stack to actually matter:

| Stage | Question it answers | Layer under test |
|---|---|---|
| 1. Foundation | What does a VPC actually isolate? | CIDR, subnets, IGW |
| 2. Traffic Flow & Security | Who decides if a packet is allowed through, and at what level? | Route tables, Security Groups, NACLs |
| 3. Private Subnet Hardening | How do you build a subnet that's *supposed* to be unreachable? | Dedicated route tables, custom NACLs |
| 4. Full Deployment | Can I reproduce all of this faster, and run real compute on it? | EC2, key pairs, VPC resource creation, NAT Gateway |
| 5. Connectivity Validation | Does it actually behave the way the design says it should? | ICMP, SSH, HTTP — proof, not assumption |

The result is a two-tier network — one public subnet fronting the internet, one private subnet deliberately cut off from it — built, broken, and fixed in that order on purpose.

---

## Architecture at a glance

```
                              Internet
                                  │
                          ┌───────┴────────┐
                          │ Internet Gateway│
                          └───────┬────────┘
                                  │
   VPC  10.0.0.0/24 (Stage 4)  ──┴─────────────────────────────────────
   │
   ├── Public Subnet  ── Route Table: 0.0.0.0/0 → IGW
   │     └── EC2 (public)
   │           SG: inbound 22/tcp (admin), 80/tcp (0.0.0.0/0) [Stage 2]
   │           Role: SSH jump point + internet-facing host
   │
   └── Private Subnet ── Route Table: local only, no IGW route [Stage 3]
         └── EC2 (private)
               SG source: Public Subnet's SG (not a raw CIDR)  [Stage 4]
               NACL: deny-all baseline, ICMP opened deliberately [Stage 3 → 5]
               Internet egress (if needed): via NAT Gateway, no public IP required
```

The public/private split isn't cosmetic — every rule above exists because of a specific decision made at a specific stage, documented below.

---

## Stage 1 — Foundation: What a VPC Actually Isolates

**Project:** [Build a Virtual Private Cloud](http://learn.nextwork.org/projects/aws-networks-vpc)

A VPC is a logically isolated network boundary inside AWS — it doesn't grant compute or storage on its own, it defines the address space and topology that those resources live inside. AWS provisions a default VPC per account specifically so this boundary doesn't become a precondition for launching something as simple as an EC2 instance — the abstraction is intentional, not a shortcut.

![VPC creation](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-vpc_2facf927)

Two structural decisions happen at this stage that everything later depends on:

- **The CIDR block** sets the address space ceiling for the entire VPC before a single resource exists inside it.
- **Public vs. private is a routing property, not a label.** A subnet is public *only* because its route table sends `0.0.0.0/0` traffic to an Internet Gateway. Nothing else makes it public — not naming convention, not intent, not the AZ it's in.

I also enabled auto-assign public IPv4 on the public subnet — functionally the cloud equivalent of DHCP handing out addresses on a LAN, except scoped to a subnet's launch behavior rather than a physical broadcast domain.

![Subnet configuration](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-vpc_157c4219)

**Internet Gateway attached.** Without this single step, the VPC has zero ability to send or receive a packet from outside itself — the route table can point at it, but there's nothing to point *at* until it's attached.

![Internet Gateway attached](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-vpc_4ae90410)

---

## Stage 2 — Traffic Flow & Security: Three Layers, Three Jobs

**Project:** [VPC Traffic Flow and Security](http://learn.nextwork.org/projects/aws-networks-security)

This was the stage where I stopped treating "security" as one setting and started treating it as three independent control planes that happen to overlap:

### Route tables — *where does the packet go*
A route table doesn't filter anything — it's pure direction-finding. Every route is a `(destination, target)` pair. My internet-bound route was `0.0.0.0/0 → igw-xxxx`: anything not matching a more specific local route (like the VPC's own CIDR) gets handed to the Internet Gateway. No route, no path — regardless of how permissive the firewall rules are.

![Route table configuration](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-security_0a07b191)

### Security Groups — *stateful, instance-level*
Security Groups are attached to ENIs, not subnets, and they're **stateful**: a request out automatically permits its response back in, no matching outbound rule required. I opened inbound `80/tcp` from `0.0.0.0/0` for HTTP and left outbound at its default allow-all, since outbound restriction wasn't a goal at this stage.

![Security group rules](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-security_92b0b0b4)

### Network ACLs — *stateless, subnet-level*
NACLs evaluate **every packet independently in both directions** — a NACL has no memory of "this is a response to something I allowed." That statelessness is the entire reason a custom NACL needs both an inbound *and* an outbound rule for the same traffic where a Security Group would only need one.

![Network ACL rules](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-security_4faeb056)

| | Security Group | Network ACL |
|---|---|---|
| Scope | Instance (ENI) | Subnet |
| State | Stateful | Stateless |
| Rule types | Allow only | Allow + Deny |
| Default (new VPC) | Allow all outbound, deny inbound | Allow all, both directions |
| Default (custom) | N/A | **Deny all, both directions** |

That last row is the detail most people get backwards: a **default** NACL starts permissive; a **custom** NACL you create starts at deny-all. I leaned on exactly that distinction in Stage 3.

---

## Stage 3 — Private Subnet Hardening: Building Unreachability on Purpose

**Project:** [Creating a Private Subnet](http://learn.nextwork.org/projects/aws-networks-private)

Anyone can leave a subnet private by not adding an IGW route. The harder, more deliberate version is making a subnet **provably** isolated — where isolation is the result of explicit rules, not the absence of a step.

![Private subnet creation](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-private_afe1fdbd)

**Decoupling from the default route table.** By default, every new subnet inherits the VPC's main route table. Mine had already been modified with an IGW route to support the public subnet — which meant, structurally, it was now a *public* route table wearing a private subnet's name. I created a dedicated route table for the private subnet containing exactly one rule: local traffic only, no `0.0.0.0/0` entry at all. Not a deny rule — an *absence* of a route, which is the more rigorous form of "no internet access" because there's nothing to misconfigure later.

![Dedicated private route table](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-private_b4b904b5)

**A custom NACL, deny-all in both directions.** Per the Stage 2 table, this is the default behavior of any NACL I author myself — so the private subnet started from zero trust and earned access back rule by rule, rather than starting open and hoping nothing was missed.

![Custom NACL, deny-all baseline](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-private_1ed2cb07)

**CIDR non-collision, scoped correctly.** The public and private subnets cannot share a CIDR block *inside* the VPC — that's a basic routing conflict. But across separate VPCs, identical private CIDR ranges are completely fine, since they're RFC 1918 address space with no global meaning; the only scenario where it bites you is VPC peering, where overlapping ranges become genuinely ambiguous to route.

This stage produced a subnet that was private by **construction** — and that construction is precisely what Stage 5 was built to test.

---

## Stage 4 — Full Deployment: Compute, Trust Boundaries, and Repeatable Infrastructure

**Project:** [Launching VPC Resources](http://learn.nextwork.org/projects/aws-networks-ec2)

With the network model proven, this stage put real compute on it — and pressure-tested the design against actual access requirements.

**Key pairs as the access control root.** SSH key pairs are the credential that makes remote terminal access possible at all; without the matching private key (`.pem` — Privacy-Enhanced Mail encoding) no amount of network-level access gets you a shell. I treated this as the first trust boundary, before any Security Group rule.

**Separate security groups by trust boundary, not convenience.** The public and private instances each got their *own* Security Group. The lazy version of this build shares one SG across both — but that means every rule change applies uniformly to a host that's internet-facing and one that explicitly isn't, which collapses two different threat models into one. Different exposure levels demand different rule sets.

![Public EC2 networking configuration](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-ec2_88727bef)

**The private SG's source is a Security Group, not a CIDR.** This is the detail that separates a tutorial setup from a real one: the private instance's inbound SSH rule doesn't allow a subnet range — it allows *traffic from the public Security Group itself*. That means access follows the SG attachment, not an IP address. Any instance carrying that SG can reach the private host (key permitting), and if the public instance's IP ever changes, the rule doesn't need touching. This is identity-based access control implemented at the network layer.

![Private EC2 security group sourcing the public SG](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-ec2_4a9e8014)

**Rebuilding the VPC top-down, with NAT.** Round two used the all-in-one VPC creation flow — subnets, route tables, and DNS settings generated together from the VPC wizard rather than assembled piece by piece. Two details worth flagging:

- The number of selectable public subnets is **capped by the number of Availability Zones chosen**, not an arbitrary console limit — AWS won't let you spread subnets across AZs you didn't select.
- This flow optionally provisions a **NAT Gateway**, which lets private-subnet resources *initiate* outbound internet connections (e.g., for package updates) without ever holding a public IP — asymmetric access by design: outbound yes, inbound never.

![VPC resource map with NAT Gateway](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-ec2_1cbb1b88)

---

## Stage 5 — Connectivity Validation: Proving the Design, Not Assuming It

**Project:** [Testing VPC Connectivity](http://learn.nextwork.org/projects/aws-networks-connectivity)

A network diagram is a claim. This stage is where I made the infrastructure back that claim up, layer by layer — and where the design from Stages 2–4 got tested against a real failure.

**1. SSH reachability — EC2 Instance Connect.**
First attempt failed outright: port 22 wasn't open to the connecting source. Fixed by correcting the inbound rule governing SSH access from the route/security path into the instance — confirming that Stage 2's "allow only what you need" principle has a cost if you under-scope it on the first pass.

![EC2 Instance Connect](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-connectivity_88727bef)

**2. Internal connectivity — ICMP between tiers.**
From the public instance, `ping 10.0.1.64` against the private instance hung indefinitely — no response, no error, just silence. That signature (not a "connection refused," a true timeout) is the fingerprint of a packet being **silently dropped**, not a routing failure. Tracing it back: the private subnet's NACL — deny-all by design since Stage 3 — had no allowance for ICMP traffic. Once it was time to allow internal diagnostics, I added the specific inbound rule for ICMP rather than loosening the NACL generally, preserving the deny-all baseline for everything else.

![Troubleshooting ICMP connectivity](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-connectivity_4a9e8014)

This is the single most important debugging move in the whole project: a hang means something upstream is dropping the packet without telling you; a hard error means something is actively refusing it. Different signatures, different layers, different fixes.

**3. External connectivity — `curl` vs. `ping`, on purpose.**
`curl http://example.com` from the public instance returned the page's raw HTML — full Layer 7 round trip. I used this deliberately alongside `ping` to draw a real distinction:

![curl request from the public instance](http://learn.nextwork.org/elated_orange_swift_popokatea/uploads/aws-networks-connectivity_8ee57662)

| | `ping` | `curl` |
|---|---|---|
| Protocol | ICMP | Application layer (HTTP/FTP/etc.) |
| Confirms | Host is reachable | A *specific service* is actually responding |
| Failure tells you | Network path issue | Could be DNS, app, port, or network |

A host can be fully pingable with its web server down, and fully un-pingable (ICMP blocked) while its HTTP service works perfectly — they test different things, and conflating them is a common root-cause-analysis mistake.

---

## What this build actually demonstrates

- **Layered defense, applied correctly.** Route tables, Security Groups, and NACLs were never used interchangeably — each stage used the control plane built for the job, including knowing when a routing absence is more correct than a deny rule.
- **Identity over IP for internal trust.** The private instance trusts a Security Group, not a CIDR — access control that survives infrastructure churn.
- **Debugging by failure signature.** A hang and a hard error get diagnosed differently in this build, not just "fixed until it works."
- **Repeatable infrastructure, not one-off clicking.** Stage 4's full-VPC rebuild proves the same topology can be reconstructed faster and more consistently the second time.
- **CLI-aware.** The project extension into AWS CLI / CloudShell for EC2 provisioning inside the public subnet shows the console isn't the only — or final — interface to this design.

---

## Source Projects

| # | Title | Link |
|---|---|---|
| 1 | Build a Virtual Private Cloud | [learn.nextwork.org/projects/aws-networks-vpc](http://learn.nextwork.org/projects/aws-networks-vpc) |
| 2 | VPC Traffic Flow and Security | [learn.nextwork.org/projects/aws-networks-security](http://learn.nextwork.org/projects/aws-networks-security) |
| 3 | Creating a Private Subnet | [learn.nextwork.org/projects/aws-networks-private](http://learn.nextwork.org/projects/aws-networks-private) |
| 4 | Launching VPC Resources | [learn.nextwork.org/projects/aws-networks-ec2](http://learn.nextwork.org/projects/aws-networks-ec2) |
| 5 | Testing VPC Connectivity | [learn.nextwork.org/projects/aws-networks-connectivity](http://learn.nextwork.org/projects/aws-networks-connectivity) |

---

**Built as part of AWS SAA-C03 preparation**, treating the certification's networking domain as something to actually construct and break, not just memorize.
