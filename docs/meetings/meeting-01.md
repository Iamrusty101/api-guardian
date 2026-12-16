# Meeting 01 — API Guardian

> **Working draft, not verified historical minutes.** This outline is based on the project brief and issue list. Confirm the year, attendees, discussion, decisions, and actions against what actually happened before treating it as an official record.

- **Date:** 9 December 2026 (year inferred; verify)
- **Attendees:** To confirm

## Purpose

Agree on the goals and initial build plan for API Guardian, a serverless AWS platform for API health and performance monitoring.

## Discussion outline

- Confirm which three API endpoints the platform will monitor and what health/performance data should be collected.
- Discuss a proposed event-driven AWS design using a monitoring Lambda, EventBridge scheduling, S3 for endpoint configuration, and CloudWatch for metrics and dashboards.
- Discuss incident handling, including CloudWatch alarms and SNS notifications, an incident logging Lambda, and DynamoDB records.
- Review the need for an AWS CDK project, unit and integration testing, and project documentation.

## Proposed follow-up actions

| Action | Planned owner(s) |
| --- | --- |
| Finalise system requirements and confirm the three API endpoints | Aashish and Samrat |
| Design the system architecture and set up the AWS CDK project | Aashish |
| Develop the monitoring Lambda and configure S3 and EventBridge | Aashish |
| Configure CloudWatch metrics, dashboard, alarms, and SNS | Samrat |
| Develop incident logging and configure DynamoDB incident records | Samrat |
| Prepare test cases, test evidence, and project documentation | Samrat and Aashish |

## Decisions and open questions

- **To verify:** confirm the architecture and AWS service choices after requirements are finalised.
- **Open:** select the three endpoints and define monitoring intervals, timeouts, and incident criteria.
- **Open:** confirm action owners, deadlines, and the next meeting date.
