# How Amiga quoting and booking work

[Repository home](../README.md) · [Services](services.md) · [Service areas](service-areas.md) · [How booking works](how-booking-works.md) · [Architecture](architecture.md)

Amiga’s customer flow connects service selection, the current quote or estimate, availability, payment details, and the booking record. The goal is a self-serve path when the job fits the operating model and a clear human-review path when it does not.

[Open the live quote flow](https://amigaclean.com/?quote=open)

## 1. Choose the service and describe the home

The quote flow starts with the service and the job details that materially affect scope.

Depending on the service, the flow can ask about:

- Home size and room counts.
- Condition.
- Move-in or move-out scenario.
- Requested add-ons.
- City or service address.
- Recurring cadence.
- Supporting details for a more complex job.

The public repository does not repeat the pricing rules. The live engine is the source of truth.

## 2. See the current quote or estimate

For a standard job, the flow can present the current result based on the selected service, home details, and service-area context.

Some jobs are estimates or require review. Examples include remote-route work, post-construction projects, large homes, heavy conditions, or another combination that needs a closer operational check.

A review path is a product feature, not a failure of the quote flow. It prevents an automatic promise when the scope or route is uncertain.

## 3. Choose from offered availability

Amiga’s schedule is intended to offer windows that fit the estimated service duration, geographic route, and current capacity.

For recurring service, cadence matters before the schedule is finalized because a first visit is not enough; the selected window also needs to support future visits as reliably as possible.

When the system cannot offer a safe standard window, the customer can enter a review path instead of inventing an arbitrary time that the operation may not be able to keep.

## 4. Add payment details

The secure payment step saves a payment method so the booking can be completed.

Adding payment details does not mean every booking is charged immediately. Depending on the booking path, the system may create an authorization that can be captured later. A saved payment method, an authorization, a secured booking, and a completed charge are distinct states.

Customer-facing language should stay simple:

> Add your payment details and complete the booking online.

## 5. Complete or secure the booking

When the quote, schedule, required acknowledgements, and payment-details step are complete, the customer can secure the booking online.

A standard-path booking can be completed in the flow. A review-required job may remain pending until Amiga confirms the scope, date, or arrival window.

Remote-route visits in San Gregorio, Pescadero, Loma Mar, and La Honda are estimate-only. Amiga confirms the service date and arrival window by hand before finalizing the booking.

## 6. Hand the booking to operations

The customer-facing booking becomes operational work:

```text
Confirmed service and scope
→ service-duration context
→ route and arrival window
→ assigned work
→ checklist and saved notes
→ completion and payment follow-through
```

The public repository explains this handoff at a high level. Customer, staff, property, and route details remain private.

## The first booking exposed the real system

### What happened

The first customer liked the site and attempted to finish the booking. The Stripe payment step was still connected to a test/demo path, so the customer could not complete it.

### What changed

I corrected the blocker quickly, retested the customer path from quote through the payment step, and made sure the booking could be completed. The customer then booked for the next day.

### What it proved

A polished local-service website is not enough. The quote, schedule, payment-details step, booking record, and operational handoff have to agree.

That first booking became an early test of the operating system. It is not a testimonial about the completed service, and no customer identity, address, price, or post-service claim belongs in the public story.

## What the repository promises—and what it does not

This repository can promise:

- A clear explanation of Amiga’s current service and booking model.
- Links to the live source of current quote, estimate, scope, and availability information.
- Correct separation between payment details, authorization, charge, and booking state.
- Honest disclosure when a job needs human review.

This repository does not promise:

- A fixed price.
- Availability for every date.
- Automatic confirmation for every job.
- An instant remote-route commitment.
- That every secured booking has already been charged.

## Next step

[Choose a service](services.md), [find your city](service-areas.md), or [open the live quote flow](https://amigaclean.com/?quote=open).
