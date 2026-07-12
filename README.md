# Amiga Cleaning Services

**Clear scope. A live quote or estimate for the home and service area. A booking path connected to how the work is actually run.**

Amiga is an owner-operated residential cleaning service across San Francisco, the Peninsula, the Coastside, and the South Bay. Customers can compare four structured services, see the current quote or estimate for the job, add payment details, and secure the booking online. Larger, unusual, and remote-route jobs are reviewed by hand.

[Get the current quote or estimate](https://amigaclean.com/?quote=open) · [Browse service areas](https://amigaclean.com/areas)

## Start here

### For customers

1. [Compare Amiga’s cleaning services](docs/services.md)
2. [Find your city](docs/service-areas.md)
3. [See how quoting and booking work](docs/how-booking-works.md)
4. [Open the live quote flow](https://amigaclean.com/?quote=open)

### For technical readers

Read [the public-safe architecture](docs/architecture.md) for the system behind service definitions, zone-aware quoting, availability, booking, route-day planning, checklists, and service notes.

## Four structured services

- [Recurring house cleaning](https://amigaclean.com/services/recurring-clean)
- [Deep cleaning](https://amigaclean.com/services/deep-clean)
- [Move-in and move-out cleaning](https://amigaclean.com/services/move-out-clean)
- [Post-construction cleaning](https://amigaclean.com/services/post-construction)

The live service pages and quote flow are the source of truth for current scope, availability, and pricing. This repository does not publish price values.

## What makes Amiga different

### One operating model from page to service

The public service pages, quote flow, schedule, route context, checklist, and service notes are designed around the same service definitions. The goal is to reduce the gap between what a customer selects and what the team is prepared to deliver.

### Owner-operated

Amiga is a real local service business, not a marketplace or a lead form that passes the work elsewhere. The owner stays close to quoting, booking, service design, and operating decisions.

### W-2 employee model

Amiga’s model uses W-2 employees rather than independent contractors. That supports training, accountability, and a more consistent operating standard as the team grows.

### Zone-aware quoting and route-day logistics

A service visit is not operationally identical in every city on every date. Amiga’s quote and availability flow can account for service area and route context. The customer sees the current result in the live flow instead of a price copied into this repository.

### Human review where it matters

Large homes, heavy conditions, post-construction projects, and remote-route visits can need human review. Amiga does not force every job through an automatic path when the scope or logistics need a closer look.

### Structured scope and real service notes

Each service has a defined scope rather than a vague “standard clean.” Public-safe service notes help document checklist focus, local context, and lessons that can improve future service design without exposing a customer or property.

## Why I’m building it

I’m building Amiga as both a cleaning business and the operating system behind it.

Many local-service websites stop at a form. The actual quote, schedule, payment step, route, checklist, and customer context live in separate tools and drift apart. Amiga is an attempt to make those layers describe the same work.

The goal is not to make cleaning sound technical. The goal is to use software where it creates a clearer customer promise and a more executable service.

## The first booking exposed the real system

The first customer liked the site, then reached a Stripe payment step that was still in test/demo mode and could not complete the booking. I corrected the blocker quickly, checked the path end to end, and the customer booked for the next day.

The lesson was simple: the pages are not the product by themselves; quote, payment details, and booking completion have to work as one path.

[Read the fuller booking story](docs/how-booking-works.md#the-first-booking-exposed-the-real-system)

## Public system overview

```text
Service and city pages
→ structured quote inputs
→ live quote or estimate
→ availability or human review
→ payment details
→ secured booking
→ route and checklist execution
→ public-safe service notes and learning
```

The production application is private. This repository documents the public service model and the public-safe architecture behind it.

## Technology

Amiga’s application uses TypeScript, React, TanStack Router, Cloudflare-based delivery, and custom service-business logic. The important part is not the dependency list; it is the connection among customer decisions, quote logic, booking state, and delivery operations.

## Public/private boundary

This repository can explain:

- Service families and service-area structure.
- Customer-facing quote and booking concepts.
- Route-day and human-review principles.
- High-level application architecture.
- Public-safe service notes.

It does not publish:

- Price formulas or internal thresholds.
- Customer, property, staff, or route data.
- Provider configuration.
- Database design.
- Detailed internal operating procedures.

## Live links

- [Amiga Cleaning Services](https://amigaclean.com)
- [Service areas](https://amigaclean.com/areas)
- [Current quote or estimate](https://amigaclean.com/?quote=open)

---

Amiga is owner-operated and built in public where doing so helps customers and builders understand the service. Production data and private operations stay private.
