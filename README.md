# complaint-Form-project-

# Customer Complaint Automation System | n8n

An intelligent customer complaint management workflow built with **n8n, JavaScript, and AI Agents**. The system automates complaint validation, AI-powered duplicate detection, classification, department routing, priority handling, escalation, and customer notifications.

## Project Overview

This project automates the customer complaint management process, from initial submission to processing, classification, and notification.

It combines rule-based automation with AI-powered content analysis to handle complaints more efficiently, reduce duplicate records, improve department assignment, and maintain organized complaint records.

## The Problem

Manually managing customer complaints can create several operational challenges:

- **Duplicate Complaints:** Customers may submit multiple complaints about the same issue, creating unnecessary records and additional work.
- **Incorrect Routing:** Complaints may be assigned to the wrong department, delaying resolution.
- **Lack of Prioritization:** High-priority complaints may not receive immediate attention.
- **Poor Complaint Tracking:** Without centralized records, tracking complaint history and follow-up actions becomes difficult.
- **Manual Communication:** Customer confirmations and internal notifications require additional time and effort.
- **Inconsistent Validation:** Invalid or incomplete submissions may enter the complaint management process.

## The Solution

I developed an automated complaint management workflow using n8n, JavaScript, Google Sheets, Gmail, and an AI Agent.

The system automates the complaint lifecycle through:

- Automated complaint submission and validation.
- Customer-based filtering to retrieve potentially related complaints.
- AI-powered comparison to identify genuine duplicate complaints.
- Automatic complaint classification and department routing.
- Priority management and escalation.
- Automated email notifications.
- Centralized complaint logging using Google Sheets.

By combining traditional business rules with AI-based analysis, the system distinguishes between repeated complaints and different issues submitted by the same customer.

## Workflow Overview

The workflow is organized into separate processing sections to handle different complaint scenarios.

![Workflow Overview](screenshots/workflow-overview.png.png)

## Business Logic

### 1. Input Validation

Before processing a complaint, the system validates the submitted information:

- Required fields must not be empty.
- Phone number format must be valid.
- Email address format must be valid.
- Complaint date must not be in the future.

Invalid submissions are rejected, logged separately, and followed by a notification explaining the validation issues.

### 2. AI-Powered Duplicate Detection

The system uses a two-stage approach to identify duplicate complaints.

**Stage 1: Customer-Based Filtering**

The workflow retrieves existing complaint records from Google Sheets using:

- Customer phone number.
- Customer email address.
- Complaint date.

This step identifies potentially related complaints submitted by the same customer.

**Stage 2: AI-Based Content Comparison**

An AI Agent receives the new complaint along with the previously retrieved complaints.

It analyzes the complaint descriptions and determines whether they represent the same underlying issue or separate problems.

For example, two complaints about a duplicate payment may represent the same issue even when their wording is different. However, a delivery complaint and a payment complaint from the same customer should be treated as separate issues.

This approach avoids relying only on matching customer information to determine whether a complaint is duplicated.

![AI Duplicate Detection](screenshots/duplicate-complaint-path.png.png)

### 3. Complaint Classification & Department Routing

After processing, complaints are categorized and assigned to the appropriate department.

| Complaint Category | Assigned Department |
|---|---|
| Payment & Refund | Finance |
| Delivery | Delivery Team |
| Product Quality | Quality Team |
| Technical Support | Technical Team |
| Other | Customer Support |

### 4. Priority Management

The workflow identifies high-priority complaints based on its configured business rules.

High-priority complaints are flagged and management is notified to ensure that urgent cases receive additional attention.

![Priority Handling](screenshots/high-priority-path.png.png)

### 5. Duplicate Handling & Escalation

The workflow applies specific rules to handle repeated complaints:

- Repeated complaints within the configured 7-day period are handled as repeat submissions.
- Older unresolved complaints are escalated for management attention.

This helps prevent repeated submissions from being treated as entirely unrelated cases while ensuring unresolved issues receive follow-up.

### 6. Logging & Automated Notifications

Google Sheets maintains structured records for different complaint processing paths.

Gmail sends separate automated notifications to:

- **Responsible Department:** Complaint details and required action.
- **Management:** High-priority alerts and escalation notifications.
- **Customer:** Complaint confirmation and next-step instructions.

Each processing path maintains its corresponding log to support complaint tracking and follow-up.

![Logging and Notifications](screenshots/new-complaint-path.png.png)

The validation part screenshot:





![Data Validation](screenshots/validation.png)
## Technology Stack

- **n8n:** Workflow automation and orchestration.
- **AI Agent:** Semantic comparison of complaint descriptions.
- **JavaScript:** Custom validation and business logic using Code nodes.
- **Google Sheets:** Complaint storage, lookup, and tracking.
- **Gmail:** Automated email notifications.
- **Google OAuth 2.0:** Authentication and integration with Google services.

## Testing

The workflow was tested using four main scenarios:

| Test Scenario | Expected Behavior |
|---|---|
| New Valid Complaint | Successful registration and notifications |
| High-Priority Complaint | Priority flag and management notification |
| Duplicate Complaint | AI-based duplicate detection and appropriate handling |
| Invalid Complaint | Validation failure, logging, and rejection |

## Project Status

**Current Status: In Progress**

### Implemented

- Web form integration.
- Input validation.
- Customer-based complaint filtering.
- AI-powered duplicate detection.
- Complaint classification.
- Department routing.
- Priority and escalation logic.
- Google Sheets logging.
- Automated email notifications.

### Planned Improvements

- WhatsApp complaint submission.
- Email-based complaint intake.
- Centralized system error-handling workflow.
- Further improvements to monitoring and escalation.

## How to Run

1. Clone or download this repository.
2. Open your n8n instance.
3. Import the exported workflow JSON file.
4. Configure your own Google Sheets and Gmail credentials.
5. Configure the required AI model credentials.
6. Connect the workflow to your Google Sheet.
7. Activate the workflow and submit a test complaint.

**Note:** Google OAuth and AI model credentials must be configured before running the workflow.

## Test Data & Privacy

All customer records and test information used in this project are fictional.

No real customer data or personal information is included.

## Author

**Ahmed Tarek Mohamed**

AI Automation | n8n | UiPath | RAG | Information Technology Student
