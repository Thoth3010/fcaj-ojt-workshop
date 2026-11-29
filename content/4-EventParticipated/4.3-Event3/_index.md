---
title: "Event 3 - AWS First Cloud AI Journey Community Day 2026"
date: 2026-10-31
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

### Event Details

- **Event Name:** AWS First Cloud AI Journey Community Day 2026
- **Date & Time:** 09:00 – 12:00, October 31, 2026
- **Venue:** 26th floor, Bitexco Financial Tower, 2 Hai Trieu Street, Ho Chi Minh City
- **Format:** In-person
- **Role:** Attendee

---

### Event Schedule

- **09:00 – 09:25 AM | Lessons Learned from Building Software Factories:** Real-world lessons from building software factories at scale, common pitfalls to avoid, and what works in practice.
- **09:30 – 09:55 AM | Education:** An educator's perspective on preparing next-generation cloud talent and bridging the gap between universities and businesses.
- **10:00 – 10:25 AM | AWS Lambda Web Functions: Rethinking Serverless Web Architecture:** How native HTTP support and **128-request multi-concurrency** redefine Serverless compute, eliminating adapter overhead, leveraging **Active CPU Billing**, and comparing Serverless against Docker on EC2/ECS with live performance benchmarks.
- **10:30 – 11:00 AM | Amazon SQS: Building Asynchronous Systems:** Why modern systems need asynchronous processing, using **Amazon SQS** to decouple and scale architectures, and practical design patterns.
- **11:00 – 11:25 AM | My 3-Month AWS Internship Journey:** Sharing a 3-month AWS internship experience, applying AWS services to real projects, and practical advice for incoming interns.
- **11:30 – 12:00 PM | Start & Maintain Consistency with Open Source Contributing:** Making a first open-source contribution from scratch, maintaining a consistent habit, and its impact on career growth.

---

### Main Content Covered

- **Modern Serverless & Asynchronous Architecture:**
  - Learned how **AWS Lambda Web Functions** remove adapter overhead with native HTTP support and **128-request multi-concurrency**, while **Active CPU Billing** optimizes cost compared to Docker on EC2/ECS.
  - Reinforced asynchronous system design principles using **Amazon SQS** to decouple components, absorb traffic spikes, and scale reliably.
- **Engineering Scale & Internship Insights:**
  - Gained practical lessons from building **Software Factories** at scale and avoiding common operational pitfalls.
  - Learned from both educators and past AWS interns on bridging academic foundations with real-world AWS project delivery during a 3-month internship.
- **Open Source Consistency:** Understood how to start contributing to open-source projects from scratch and build a sustainable habit for continuous technical growth.

#### Notes from the talks

- **Getting started with AWS.** Tran Minh Tuan introduced three resources with different uses. AWS Study Group offers community-written guides and labs, AWS Skill Builder provides structured learning, and AWS Builder Center is a place to explore technical articles and implementation experiences.
- **Organizing AI-assisted development.** In Software Factories, Henry Duc Bui described a shared workspace for instructions, context and repository information. The team reused test results when the relevant inputs stayed the same and reran checks after changes. My takeaway was that preparing context and verifying results deserve attention from the start.
- **Serverless and asynchronous processing.** The Lambda Web Functions session helped me distinguish handling HTTP requests from running background tasks. The Amazon SQS example connects directly to my AI work on SEAL. The API can accept a submission and queue the job while a separate worker grades it. If the job fails, its state and retries need to be visible.
- **Open-source contributions.** Hung Tran showed how to find issues with a small scope and clear expectations. Starting with one of those makes it easier to read the code, reproduce the problem and submit a first change. I can use the same approach when getting familiar with a new team repository.

---

### Attendance Evidence

#### Personal Check-in Photo

{{< event-photo src="images/4-EventParticipated/event3-checkin.jpg" alt="Personal check-in at Community Day on 31 October 2026, with the Amazon Simple Queue Service slide in the background." caption="Personal check-in at Community Day on 31 October 2026, with the Amazon Simple Queue Service slide in the background." >}}

#### Event Photographs

The team lead shared the poster, talk photographs and group photo in this section.

{{< event-photo src="images/4-EventParticipated/tu-lieu/community-day-2026/poster.png" alt="Announcement poster for AWS First Cloud AI Journey Community Day 2026." caption="Announcement poster for AWS First Cloud AI Journey Community Day 2026." >}}

{{< event-photo src="images/4-EventParticipated/tu-lieu/community-day-2026/group-check-in.jpg" alt="Group photo of FCAJ Community Day attendees at Bitexco." caption="Group photo of FCAJ Community Day attendees at Bitexco." >}}

{{< event-photo src="images/4-EventParticipated/tu-lieu/community-day-2026/opening-learning-resources.jpg" alt="Opening-session slide introducing AWS learning resources and labs." caption="Opening-session slide introducing AWS learning resources and labs." >}}

{{< event-photo src="images/4-EventParticipated/tu-lieu/community-day-2026/henry-control-workspace.jpg" alt="Shared workspace diagram from the Software Factories session." caption="Shared workspace diagram from the Software Factories session." >}}

{{< event-photo src="images/4-EventParticipated/tu-lieu/community-day-2026/thinh-nguyen-lambda.jpg" alt="Presentation on AWS Lambda Web Functions." caption="Presentation on AWS Lambda Web Functions." >}}

{{< event-photo src="images/4-EventParticipated/tu-lieu/community-day-2026/hung-tran-first-issues.jpg" alt="Slide showing how to find a suitable first open-source issue." caption="Slide showing how to find a suitable first open-source issue." >}}

---

### Key Takeaways & Personal Contribution

- **Asynchronous Architecture Mindset:** Insights from *Amazon SQS: Building Asynchronous Systems* clarified how message queues decouple heavy workloads to improve resilience and scalability in modern cloud systems.
- **Pragmatic Compute Trade-offs:** Live benchmarks comparing **AWS Lambda Web Functions** (**Active CPU Billing**) with Docker on EC2/ECS highlighted how to choose compute options based on actual workload characteristics.
- **Consistency & Community Contribution:** Applying the steady-habit mindset from *Open Source Contributing* to maintain consistent self-study, technical knowledge sharing, and active participation in the AWS community.
