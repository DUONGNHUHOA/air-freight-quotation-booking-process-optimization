# air-freight-quotation-booking-process-optimization
Business Process Analysis and Optimization of the Air Freight Quotation & Booking Process using BPMN 2.0 (AS-IS/TO-BE).
# Air Freight Quotation & Booking Process Optimization
Business Analyst Portfolio Project | Logistics – Freight Forwarding | BPMN 2.0 | Bizagi Modeler

## 1. Project Overview

This personal portfolio project focuses on analyzing and optimizing the **Air Freight Quotation and Booking Process** in the freight forwarding industry.

The project compares the **AS-IS process** with the proposed **TO-BE process** to identify operational bottlenecks and improvement opportunities through process automation, system integration, and workflow optimization.

Using **BPMN 2.0**, the project visualizes business activities, stakeholder responsibilities, system interactions, decision points, and exception-handling scenarios.

The proposed TO-BE process aims to reduce repetitive manual work, improve quotation accuracy, streamline airline booking activities, and enhance coordination between customers, forwarders, airlines, and co-loaders.

| Project Information | Description |
|---|---|
| Project Type | Personal Business Analyst Portfolio Project |
| Industry | Logistics – Freight Forwarding |
| Business Domain | Air Freight Operations |
| Project Focus | Business Process Analysis & Optimization |
| Modeling Tool | Bizagi Modeler |
| Modeling Standard | BPMN 2.0 |
| Process Scope | Air Freight Quotation & Booking |

---

## 2. Business Objectives

The main objectives of this project are:

- Analyze the existing quotation and booking workflow to identify operational bottlenecks and inefficiencies.
- Identify opportunities to automate repetitive quotation and booking activities.
- Improve quotation preparation through automated rate retrieval, charge calculation, and pricing support.
- Optimize airline booking workflows through booking option ranking and system-supported request handling.
- Improve coordination between Forwarders, Airlines, Co-loaders, and Customers.
- Establish structured exception-handling procedures for unsuccessful bookings, additional charges, and payment issues.
- Improve visibility and coordination throughout the quotation and booking lifecycle.

---

## 3. Project Scope

The project covers five key business areas:

| Process Area | Key Activities |
|---|---|
| Quotation Management | Shipment eligibility screening, customer quotation requests, quotation preparation, and customer approval |
| Pricing Assessment | Chargeable weight calculation, airline rate retrieval, local charges, margin application, and market benchmarking |
| Airline Booking | Flight and space checking, booking request submission, confirmation monitoring, and rebooking |
| Co-loader Booking | Space availability checking, quotation recalculation, additional cost approval, and booking confirmation |
| Documentation & Payment | Draft HAWB preparation, shipment cut-off coordination, Scale Ticket verification, payment collection, and Final HAWB issuance |

### Key Stakeholders

- **Customer:** Submits quotation requests, reviews quotations, confirms booking arrangements, approves additional charges, and completes payments.
- **Forwarder – System:** Supports quotation preparation, booking requests, automated notifications, and process monitoring.
- **Forwarder – Operations (Ops):** Reviews special cargo, handles booking exceptions, coordinates shipment preparation, and manages operational activities.
- **Airline:** Provides flight schedules, space availability, rates, and booking confirmations.
- **Co-loader:** Provides alternative space and booking services when direct airline booking is unsuccessful or unavailable.
- **e-Booking Aggregator:** Supports communication between the Forwarder and airline booking services.
- **Payment Gateway:** Processes advance payments and remaining payments.

---

# 4. AS-IS Process Analysis

The AS-IS model represents the baseline quotation and booking workflow before the proposed improvements.

The analysis focuses on understanding the existing business activities, stakeholder responsibilities, system interactions, and operational dependencies.

## 4.1. Overall Quotation & Booking Process

![AS-IS End-to-End Quotation and Booking Process](images/as-is/Air%20Freight%20Quotation%20and%20Booking%20Process%20%28AS-IS%29%20end-to-end.png)

This diagram illustrates the overall workflow from the initial customer quotation request to booking completion.

Key activities include:

- Receiving quotation requests through the web portal.
- Screening shipment eligibility and reviewing special cargo.
- Preparing and sending quotations to customers.
- Collecting customer approval and advance payment.
- Creating booking orders and handling booking requests.
- Coordinating booking confirmations and operational activities.
- Managing shipment documentation and payment activities.
- Sending the final HAWB to the customer.

## 4.2. Pricing Assessment Process

![AS-IS Pricing Assessment](images/as-is/Air%20Freight%20Quotation%20and%20Booking%20Process%20%28AS-IS%29%20pricing%20assessment.png)

This diagram describes the quotation preparation activities performed by the Forwarder.

Key activities include:

- Calculating chargeable weight.
- Searching for available flights, airline rates, and charges.
- Selecting a suitable airline and fare.
- Collecting airline rates, surcharges, and local charges.
- Applying the profit margin matrix.
- Calculating selling prices and benchmarking market rates.
- Reviewing and adjusting the quotation before finalization.

The process also illustrates interactions with external booking and airline service providers.

## 4.3. Booking Process

![AS-IS Booking Process](images/as-is/Air%20Freight%20Quotation%20and%20Booking%20Process%20%28AS-IS%29%20Booking%20process.png)

This diagram focuses on the airline booking workflow and coordination between the Forwarder, Airline, e-Booking Aggregator, and Customer.

Key activities include:

- Checking flight schedules and available space.
- Filtering and ranking booking options.
- Submitting booking requests through the e-Booking Aggregator.
- Receiving airline responses and checking booking confirmation status.
- Escalating unsuccessful booking requests to Operations.
- Contacting Airline Operations for additional space allocation.
- Considering alternative booking options and customer rescheduling.

---

# 5. TO-BE Process Design

The TO-BE model proposes an improved quotation and booking workflow through process automation, system integration, structured decision-making, and exception handling.

The proposed design follows the principle:

> **Automate Standard Cases, Escalate Exception Cases.**

Routine activities are supported by the system, while exceptional cases are assigned to Operations or require customer approval.

## 5.1. End-to-End Quotation & Booking Process

![TO-BE End-to-End Quotation and Booking Process](images/to-be/Air%20Freight%20Quotation%20and%20Booking%20Process%20%28TO-BE%29%20end-to-end.png)

This diagram illustrates the proposed end-to-end workflow after process optimization.

Key improvements include:

- System-supported shipment eligibility screening.
- Automated quotation preparation and customer notifications.
- Automated quotation validity monitoring and reminders.
- Integration with the Payment Gateway for advance payment collection.
- Structured booking order creation and booking request handling.
- Improved coordination between booking confirmation and documentation activities.

The proposed payment structure includes:

- **60% advance payment** before proceeding with the booking process.
- **40% remaining payment** during the documentation and shipment preparation stage.

The system also supports payment follow-up and customer notifications.

## 5.2. Pricing Assessment Process

![TO-BE Pricing Assessment](images/to-be/Air%20Freight%20Quotation%20and%20Booking%20Process%20%28TO-BE%29%20pricing%20assessment.png)

This diagram focuses on improving quotation preparation through system-supported pricing activities.

Key improvements include:

- Automated chargeable weight calculation.
- Integration with booking service providers to retrieve flight information and airline rates.
- Collection of airline rates, surcharges, and local charges.
- Application of the margin matrix.
- Automated selling price calculation.
- Market rate benchmarking and rate adjustment.
- Draft quotation generation for Operations review.

Operations remains responsible for reviewing the quotation draft and requesting adjustments when necessary.

After approval, the system prepares the final quotation.

## 5.3. Handle Booking Request Process

![TO-BE Handle Booking Request](images/to-be/Air%20Freight%20Quotation%20and%20Booking%20Process%20%28TO-BE%29%20handle%20booking%20request.png)

This diagram illustrates the improved airline booking workflow.

Key improvements include:

- Automated checking of available space, schedules, and airline rates.
- Filtering and ranking available booking options.
- Automated booking request submission.
- Monitoring airline responses and booking status.
- Handling response timeouts and escalating unresolved cases to Operations.
- Selecting the next-ranked booking option when the initial request is unsuccessful.
- Contacting Airline Operations when additional space allocation is required.
- Considering alternative booking options through Co-loaders.
- Coordinating with customers when rescheduling is necessary.

The proposed workflow aims to reduce repetitive manual coordination and improve the handling of unsuccessful booking requests.

## 5.4. Co-loader Booking Process

![TO-BE Co-loader Booking](images/to-be/Air%20Freight%20Quotation%20and%20Booking%20Process%20%28TO-BE%29%20co-loader.png)

This diagram describes the alternative booking process when direct airline booking is unavailable or unsuccessful.

Key improvements include:

- Sending structured space requests to Co-loaders.
- Checking shipment information and available schedules.
- Receiving Co-loader quotations and rejection responses.
- Recalculating quotations based on additional Co-loader charges.
- Requesting customer approval for additional costs.
- Finalizing Co-loader booking after customer approval.
- Updating booking status in the system.
- Sending booking confirmation to the customer.

This process provides an alternative booking solution while maintaining customer approval over additional charges.

## 5.5. Documentation & Payment Before Cut-off Time

![TO-BE Documentation and Payment Before Cut-off Time](images/to-be/Air%20Freight%20Quotation%20and%20Booking%20Process%20%28TO-BE%29%20before%20cut-off%20time.png)

This diagram focuses on shipment documentation, operational preparation, and payment coordination before the shipment cut-off time.

Key activities include:

- Generating and sending the Draft HAWB to the customer.
- Creating and assigning operational tasks to the Ops team.
- Reminding the Customer and Operations about shipment cut-off times.
- Preparing shipment documents and completing operational procedures.
- Checking in and scanning the Scale Ticket.
- Updating shipment information and issuing the debit note.
- Collecting the remaining 40% payment through the Payment Gateway.
- Handling unsuccessful payment attempts and customer payment retries.
- Sending the Final HAWB and reminding customers to track their shipments.

The proposed process improves coordination between system activities and operational preparation before shipment departure.

---

# 6. Key Improvements: AS-IS vs. TO-BE

| Business Area | AS-IS Process | TO-BE Process |
|---|---|---|
| Shipment Eligibility | Eligibility screening and special cargo review | System-supported eligibility screening with Ops escalation for exceptions |
| Pricing Activities | Multiple pricing and rate-checking activities | Automated calculations, rate retrieval, and margin application |
| Quotation Management | Quotation preparation and customer follow-up | Automated quotation support, reminders, and validity monitoring |
| Airline Booking | Booking requests and operational follow-up | Ranked booking options, response monitoring, and alternative selection |
| Booking Exceptions | Operational follow-up and alternative coordination | Structured exception handling, timeout monitoring, and escalation |
| Co-loader Coordination | Alternative booking and additional cost approval | Structured requests, quotation recalculation, and customer approval |
| Documentation | Draft and Final HAWB preparation | Improved System and Ops coordination around documentation and cut-off times |
| Payment | Advance and remaining payment activities | Payment Gateway integration and structured retry handling |

---

# 7. Expected Business Benefits

The proposed TO-BE process is expected to provide the following benefits.

### Operational Efficiency

- Reduce repetitive manual activities in quotation preparation.
- Improve the speed of rate retrieval and quotation calculation.
- Reduce unnecessary back-and-forth communication during booking.

### Process Visibility

- Improve visibility of quotation and booking statuses.
- Support tracking of airline responses and booking exceptions.
- Improve coordination between System and Operations.

### Exception Management

- Provide alternative booking options when airline booking requests fail.
- Escalate exceptional cases to Operations.
- Ensure additional Co-loader charges are approved by customers before booking finalization.

### Customer Experience

- Provide more timely quotation and booking notifications.
- Improve communication about additional charges and shipment schedules.
- Support more structured payment follow-up and documentation delivery.

*Note: These are expected benefits based on the proposed process design. Quantitative improvements have not been measured in this project.*

---

# 8. Business Rules & Process Assumptions

The BPMN models include the following proposed business rules and process parameters:

| Business Rule | Description |
|---|---|
| Advance Payment | Customer pays 60% of the total booking value before booking proceeds. |
| Remaining Payment | Customer pays the remaining 40% during the documentation and shipment preparation stage. |
| Quotation Validity | The quotation is valid for 48 hours. |
| Customer Follow-up | An automatic reminder is triggered after 24 hours without a customer response. |
| Payment Retry | Customers are given a defined period of up to 12 hours to retry an unsuccessful payment. |
| Booking Response | The booking workflow includes response monitoring and escalation mechanisms. |
| Shipment Preparation | Operational preparation is planned before the shipment cut-off time. |

*These parameters are modeled assumptions for this portfolio project. They should be validated against actual Forwarder SOPs, customer agreements, and airline policies before real-world implementation.*

---

# 9. Tools & Methodologies

| Tool / Methodology | Application |
|---|---|
| Bizagi Modeler | BPMN 2.0 process modeling |
| BPMN 2.0 | AS-IS and TO-BE process visualization |
| Business Process Analysis | Process analysis and bottleneck identification |
| Process Optimization | Workflow improvement and automation opportunities |
| System Integration Analysis | Modeling interactions with e-Booking Aggregators, Airlines, and Payment Gateways |
| Exception Handling | Modeling alternative flows, escalation, and timeout scenarios |

---

# 10. Key Skills Demonstrated

- Business Process Analysis
- AS-IS / TO-BE Process Modeling
- BPMN 2.0
- Business Requirements Understanding
- Workflow Optimization
- Logistics & Freight Forwarding Operations
- System Interaction Analysis
- Exception Handling
- Process Automation Analysis
- Cross-functional Stakeholder Coordination

---

# 11. Project Conclusion

This project demonstrates how Business Process Analysis can be applied to logistics operations to identify improvement opportunities and design a more structured workflow.

By comparing the AS-IS and TO-BE models, the project highlights opportunities to improve quotation preparation, airline booking coordination, Co-loader management, documentation, and payment activities.

The proposed process combines system automation with human decision-making to support operational efficiency while maintaining appropriate control over exceptional cases.

> **The key objective is not to automate every activity, but to automate repetitive tasks and allow Operations to focus on activities that require human judgment and coordination.**
