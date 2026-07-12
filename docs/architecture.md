# The public-safe architecture behind Amiga

[Repository home](../README.md) · [Services](services.md) · [Service areas](service-areas.md) · [How booking works](how-booking-works.md) · [Architecture](architecture.md)

I’m building Amiga as a real residential cleaning business and a purpose-built operating layer for that business.

The architecture matters only where it improves the service: clearer scope, a current quote or estimate, a realistic schedule, a secure booking path, and better execution context.

The production application is private. This document explains the public-safe system model rather than source code, database design, formulas, or private operations.

## System map

```mermaid
flowchart LR
    A[Live service and city pages] --> B[Customer quote inputs]
    B --> C[Structured service scope]
    B --> D[City zone and route-day context]
    C --> E[Live quote or estimate]
    D --> E
    E --> F{Automatic path or human review?}
    F -->|Standard path| G[Availability and booking]
    F -->|Large, remote, or complex| H[Human review]
    H --> G
    G --> I[Payment details saved]
    I --> J[Booking secured and handed to operations]
    J --> K[Route, checklist, and service execution]
    K --> L[Public-safe service notes and learning]
```

## 1. Canonical service and area data

Amiga starts with structured data rather than page-by-page improvisation.

The current public model has:

- Four service families.
- Five operating zones.
- Forty-four canonical cities in current shipped code.
- One city hub and four service pages for each canonical city in current application `main`.

The same service and area concepts should drive:

- Public navigation.
- Quote prefill.
- Scope language.
- Service-area validation.
- City-hub links.
- Operational routing context.

This reduces drift between marketing pages and the actual service model.

## 2. Structured quote inputs

The quote layer collects the facts needed to describe the work. Depending on the service, those facts can include:

- Service family.
- Move scenario.
- Home and room counts.
- Size.
- Condition.
- Add-ons.
- City.
- Requested date or cadence.

The live engine converts those inputs into the current quote or estimate and line-item context. This repository deliberately contains no price values or pricing formulas.

## 3. Zone-aware operating context

Amiga’s geography is not just a footer list.

A city belongs to an operating zone. Zone and route-day context can influence what schedule and quote path is responsible for the job.

The public-safe principle is:

> A truthful service promise accounts for where the work is and when the route can support it.

The private application can use that context for schedule evaluation. The public repository does not expose exact route plans, capacity, or staff assignments.

## 4. Automatic path and human-review path

A useful quote system knows when the inputs are within a standard operating envelope and when they are not.

The current model can treat these categories as review signals:

- Remote-route location.
- Post-construction work.
- Large scope.
- Heavy condition.
- Complex add-on combination.
- Schedule or route uncertainty.

The public repository names the categories, not the internal thresholds.

The output should be understandable to a customer:

```text
Standard path
→ continue to offered availability and booking

Needs confirmation
→ submit the details for human review
```

## 5. Availability as an operating decision

Availability is more than an open calendar square.

A useful window should fit:

- Estimated service duration.
- Travel and route context.
- Current capacity.
- The service’s occupied-home or empty-home pattern.
- Recurring repeatability when cadence is selected.

The customer should select from offered windows. A review path is safer than asking the customer to enter an arbitrary time that has not been evaluated.

## 6. Booking and payment are separate state machines

The payment-details step can save a payment method. Depending on the path, the system can also create an authorization that may be captured later.

These are distinct events:

```text
Payment details saved
≠ completed charge

Booking secured
≠ completed charge

Authorization created
≠ completed charge
```

That separation is why Amiga uses “secure the booking online” and “add payment details and complete the booking online” rather than implying universal upfront payment.

## 7. Operational handoff

A customer booking becomes an operational job with the service, timing, property context, and checklist needed to perform the work.

At a public-safe level, the handoff connects:

- Service scope.
- Scheduled date and arrival window.
- Route context.
- Assigned work.
- Checklist execution.
- Saved service notes.

The repository does not publish customer records, property details, staff assignments, route packets, or internal procedures.

## 8. Service notes as a feedback loop

Amiga’s public-safe service notes can document:

- City and service type.
- Checklist focus.
- A useful operational lesson.
- Local context that affects the work.
- A recurring customer question.
- A related live service page.

The note must remain anonymous and omit address, identity, images, access details, and private operational content.

This gives the public project a factual build-in-public layer without turning private customer work into marketing material.

## 9. Customer layer and operations layer

Amiga has two connected layers.

### Customer layer

- Service pages.
- City hubs and city-service pages.
- Quote and estimate flow.
- Offered availability or review request.
- Payment-details step.
- Booking completion.
- Customer account and communication surfaces.

### Operations layer

- Canonical service definitions.
- Quote and review logic.
- Route-day context.
- Scheduling and operational handoff.
- Checklists and saved notes.
- Feedback into service design.

The architectural claim is not that every internal action is automated. The claim is that the customer layer and operating layer share the same service model.

## 10. Technology

The current application uses:

- TypeScript.
- React.
- TanStack Router.
- Cloudflare-based application delivery.
- A private data and operations layer.
- Custom quote, booking, and service-business logic.

Technology choices can change. The durable design is the contract among structured scope, geography, quote truth, schedule truth, booking truth, and execution context.

## Public/private boundary

Safe to discuss publicly:

- Service and zone counts.
- City names and public page slugs.
- High-level quote inputs.
- Review categories.
- Booking/payment state distinction.
- Route-day concept.
- Checklist and service-note principles.
- Public technology choices.

Not published:

- Price values and formulas.
- Internal thresholds or scoring.
- Customer, property, staff, route, or payment records.
- Provider configuration.
- Database structure.
- Detailed dispatch and exception procedures.
- Private source code.

## See it from the customer side

- [Amiga Cleaning Services](https://amigaclean.com)
- [Service areas](https://amigaclean.com/areas)
- [How booking works](how-booking-works.md)
- [Open the live quote flow](https://amigaclean.com/?quote=open)
