---
title: "Event 2 - AWS Cloud & AI Day Hanoi 2026 — Ho Chi Minh City Watch Party"
date: 2026-09-29
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

### Event Details

- **Event Name:** AWS Cloud & AI Day Hanoi 2026
- **Date:** September 29, 2026
- **Location:** 26th floor, Bitexco Financial Tower, 2 Hai Trieu Street, Ho Chi Minh City
- **Format:** In-person watch party at Bitexco, following the event streamed from Hanoi
- **Role:** Watch party attendee

---

### Main Content Covered (Agenda)

The technical session on building an **Enterprise Knowledge Hub** on AWS covered six core topics:

1. **The Enterprise Knowledge Challenge:** Identifying the challenges of fragmented enterprise knowledge—scattered documents across silos, inconsistent search accuracy, and knowledge decay as teams scale.
2. **Building an Enterprise Knowledge Hub:** Architecting a centralized knowledge hub on **AWS Cloud**, standardizing ingestion, indexing, and synchronization pipelines for AI-powered consumption.
3. **Retrieval and Intelligence:** Combining **Retrieval (RAG)** techniques with foundation models to deliver context-aware answers, reduce hallucinations, and accelerate internal knowledge discovery.
4. **Security and Governance:** Applying enterprise security and data governance controls—enforcing role-based access control, protecting sensitive information, and maintaining compliance boundaries.
5. **Delivery and Proven Results:** Measuring real-world impact after rollout, including search efficiency, response accuracy, and operational productivity gains.
6. **Roadmap to Enterprise Adoption:** Structuring a practical roadmap from initial proof-of-concept (PoC) to full-scale enterprise adoption across teams.

#### Keynote sessions streamed at Bitexco

- **Start with the problem.** The examples in the keynote showed why choosing a cloud service or an AI model starts with understanding the people, data and outcomes involved. For an Enterprise Knowledge Hub, that means picking common employee questions and deciding how to judge search quality before expanding the document collection.
- **Engineering decisions behind a service.** In *Invisible Engineering*, Werner Vogels used examples such as AWS Nitro System and Lambda to discuss performance, isolation and reliability. It made me pay more attention to operational requirements that are easy to miss when looking at an interface or a working demo.
- **Verification when AI accelerates development.** The Katalon talk asked how teams can keep verification up to speed when tools generate changes more quickly. My takeaway was to tie important changes to specific test cases, keep logs that can explain failures, and make the evidence available before release.

#### Applying the ideas to SEAL's AI workflow

When reviewing the AI pipeline in SEAL, I can use those ideas to define acceptance checks early. A valid submission should go through the workflow and return a result. Missing data or a worker failure should produce a clear job state and enough information to investigate. That gives me a way to assess how the system handles failures alongside the quality of the scores the model returns.

---

### Attendance Evidence

#### Personal Check-in Photo

{{< event-photo src="images/4-EventParticipated/event2-checkin.jpg" alt="Personal check-in at the watch party with my AWS Cloud & AI Day Hanoi 2026 attendee badge." caption="Personal check-in at the watch party with my AWS Cloud & AI Day Hanoi 2026 attendee badge." >}}

#### Event Photographs

The team lead shared the venue and session photographs below from the Bitexco watch party.

{{< event-photo src="images/4-EventParticipated/tu-lieu/aws-cloud-day/watch-party-venue.jpg" alt="The watch party venue at Bitexco, Ho Chi Minh City." caption="The watch party venue at Bitexco, Ho Chi Minh City." >}}

{{< event-photo src="images/4-EventParticipated/tu-lieu/aws-cloud-day/keynote-session.jpg" alt="A keynote from Hanoi shown on the screen at the watch party." caption="A keynote from Hanoi shown on the screen at the watch party." >}}

{{< event-photo src="images/4-EventParticipated/tu-lieu/aws-cloud-day/security-testing-gap.jpg" alt="Slide about the gap between development speed and security testing capacity." caption="Slide about the gap between development speed and security testing capacity." >}}

{{< event-photo src="images/4-EventParticipated/tu-lieu/aws-cloud-day/guardrails-observability.jpg" alt="Slide on guardrails and observability in enterprise AI systems." caption="Slide on guardrails and observability in enterprise AI systems." >}}

---

### Key Takeaways & Personal Contribution

- **Data Architecture Drives AI Quality:** For enterprise AI applications, organizing a reliable **Enterprise Knowledge Hub** and **Retrieval** pipeline is just as critical as model selection.
- **Security & Governance by Design:** Integrating internal documents into RAG workflows requires strict access control so users only retrieve information they are authorized to view.
- **Phased Production Roadmap:** Moving from PoC to enterprise adoption with measurable metrics provides a practical blueprint applicable to designing scalable AI pipelines in my OJT internship.
