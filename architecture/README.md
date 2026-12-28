# System Architecture

## Project Overview

This project uses a Multi-Agent architecture to automate CRM operations for a service business.

The system is built with n8n, Google Sheets and Gemini AI.

## Main Components

### 1. Master Orchestrator
Receives user requests and routes tasks to the appropriate agents.

### 2. Customer Agent
- Searches customer records.
- Validates customer information.
- Updates existing customer records.
- Detects duplicate phone numbers.

### 3. Sales Agent
- Reads service information.
- Provides service details and pricing.
- Routes booking requests to the Booking Agent.

### 4. Booking Agent
- Checks appointment availability.
- Prevents double booking.
- Creates appointment records.

### 5. Follow-up Agent
- Prepares follow-up message drafts.
- Checks customer communication consent.
- Prevents duplicate follow-up records.

## Technology Stack

- n8n: Workflow automation
- Google Sheets: CRM and appointment database
- Gemini AI: AI reasoning and task processing

## Workflow

User Request → Master Orchestrator → Specialized Agent → Google Sheets → Response

## Important Notes

The project has been tested with 9 end-to-end scenarios.

Actual workflow exports and sanitized screenshots will be added after security review.
