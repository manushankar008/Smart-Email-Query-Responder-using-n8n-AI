# Smart Email Query Responder

An n8n-based email automation prototype built during my software automation internship. The workflow is designed to classify incoming work-related email, record the query, retrieve relevant policy context, and prepare an AI-assisted response.

## Problem

Teams repeatedly answer similar internal questions about company policies. This project explores how workflow automation and retrieval-augmented generation (RAG) can reduce repetitive manual replies while keeping a record of incoming queries.

## Workflow

1. Gmail receives an incoming message.
2. An AI classification step determines whether the message is relevant to the workflow.
3. The email subject and body are logged in a spreadsheet.
4. A vector-search component is intended to retrieve relevant policy information.
5. An AI agent uses the available context to draft a response.
6. The workflow sends a reply through Gmail.

## Technology

- **n8n** — workflow orchestration
- **Gmail** — email trigger and reply
- **Google Sheets** — query logging
- **Supabase Vector Store** — policy-context retrieval
- **LLM integration** — classification and response generation

## Workflow export

The repository includes an n8n workflow export:

- [Smart_Email_Query_Responder.json](./Smart_Email_Query_Responder.json)

Import it into an n8n instance only after reviewing every node and replacing the example or account-specific integrations with your own credentials and resources.

## Setup

1. Run an n8n instance.
2. Import the workflow JSON.
3. Configure Gmail, Google Sheets, Supabase, and model-provider credentials inside n8n's credential manager.
4. Point the vector-store workflow to a policy document collection you control.
5. Review the classifier, retrieval, and reply nodes before enabling the workflow on a real mailbox.
6. Test with non-sensitive sample emails before connecting a production inbox.

No credentials are included as setup instructions. Do not commit API keys, OAuth tokens, mailbox data, private policy documents, or live spreadsheet identifiers.

## Current scope and limitations

- This repository contains an exported workflow rather than a standalone application or hosted service.
- The workflow should be treated as an internship prototype until its retrieval path, error handling, and permissions have been validated in the target n8n environment.
- AI-generated replies require human review before being used for sensitive, legal, HR, or policy-critical communication.
- Do not use real employee or customer data in testing without appropriate authorization and data-protection controls.

## Screenshots

The original workflow screenshots are available in the repository's GitHub attachment history and earlier README version.

## Author

**Manu Shankar** — B.Tech Computer Science and Engineering (Data Science)
