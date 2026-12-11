# AI Receptionist for Residential Cleaning

An end-to-end AI receptionist built with **Bolna AI**, **Make.com**, **Google Sheets**, and **Google Drive**.

The project handles inbound calls for **ABC Cleaners**, a fictional residential cleaning business. It collects caller requirements through a graph-based voice conversation, extracts structured data, and stores each completed enquiry in Google Drive.

The repository contains the Bolna graph-agent definition and the Make.com scenario blueprint used to build the workflow.

Sample Call recording - https://drive.google.com/file/d/1W4eJcaJZLgzudP7Rof2TqRRHZha_PU39/view?usp=sharing

## Project overview

The agent acts as a virtual receptionist that:

- Answers inbound calls through a Bolna-connected phone number
- Identifies the requested residential cleaning service
- Collects customer contact and property details
- Captures scheduling preferences and special instructions
- Reads back the complete enquiry for confirmation
- Handles caller corrections
- Sends the completed call record to Make.com through a webhook
- Deduplicates incoming call events using the Bolna execution ID
- Adds the enquiry to a Google Sheets lead register
- Creates a Google Drive document containing the full call record

ABC Cleaners is a demonstration business. The project collects enquiries; it does not provide live pricing, check calendar availability, or create confirmed bookings.

## Architecture

```mermaid
flowchart LR
    A[Inbound caller] --> B[Bolna phone number]
    B --> C[Graph-based AI receptionist]
    C --> D[Requirements collected through graph transitions]
    D --> E[Caller confirmation or correction]
    E --> F[Call ends]
    F --> G[Bolna completed-call webhook]
    G --> H[Make.com custom webhook]
    H --> I[Validate completed enquiry]
    I --> J[Search for existing execution ID]
    J -->|Already exists| K[Stop duplicate processing]
    J -->|New execution| L[Add Google Sheets row]
    L --> M[Create Google Drive call record]
```

The integration is deliberately **post-call**. Make.com is not invoked as a live tool during the conversation, avoiding external API latency while the caller is speaking.

## Repository contents

| File | Purpose |
|---|---|
| `bolna-graph-agent.json` | Bolna graph-agent definition, including conversation nodes, transitions, prompts, and inline extraction parameters |
| `make-scenario-blueprint.json` | Make.com scenario blueprint for webhook processing, validation, deduplication, and Google Workspace storage |
| `README.md` | Project documentation and setup instructions |

The JSON files are starting templates. Account-specific connections, identifiers, webhook settings, and Google Drive locations must be configured during import.

## Conversation flow

The Bolna agent uses separate nodes for distinct collection tasks.

### 1. Service requirements

The agent identifies the requested service:

- Standard cleaning
- Deep cleaning
- Move-in or move-out cleaning
- Other residential cleaning

### 2. Customer details

The agent collects:

- Customer name
- Best callback number
- Service address

The address is collected in smaller components to reduce transcription and extraction errors:

- Street address and apartment/unit number
- City
- State or region
- Postal or ZIP code

### 3. Property and cleaning details

The agent collects:

- Number of bedrooms
- Number of bathrooms
- One-time or recurring service
- Preferred date and time window
- Priority areas, pets, access notes, and other instructions

### 4. Confirmation and correction

The agent reads back the complete enquiry once.

The caller can then:

- Confirm that all details are correct
- Identify something that needs correction

Confirmed enquiries continue to a static closing node. Corrections are captured as notes for review by the ABC Cleaners team.

The agent does not represent an enquiry as a confirmed appointment.

## Structured data collection

Bolna’s graph transitions use **Intent conditions** with inline extraction parameters.

Each parameter is attached to an outgoing transition rather than to the node itself. After a successful transition, the captured value becomes available in the graph context and can be referenced in later prompts.

At the end of the call, the collected values are included in the execution webhook under:

```json
{
  "node_extracted_data": {
    "service_type": "Deep",
    "customer_name": "Jane Cooper",
    "callback_number": "+14155550123",
    "street_address": "12 Market Street, Apt 4B",
    "city": "Springfield",
    "state_region": "CA",
    "postal_code": "90001",
    "bedrooms": 3,
    "bathrooms": 2.5,
    "frequency": "One-time",
    "preferred_schedule": "18 December, morning",
    "special_instructions": "Prioritize the kitchen and bathrooms.",
    "confirmation_status": "Confirmed"
  }
}
```

The Make.com scenario combines the address components into one service-address value before storing the enquiry.

## Make.com workflow

The scenario performs the following steps:

### 1. Receive the execution webhook

A **Custom webhook** receives Bolna’s execution payload.

The webhook can be protected using:

- API-key authentication through the `x-make-apikey` header
- IP restrictions limited to Bolna’s published webhook source addresses

### 2. Filter valid enquiries

The scenario checks that:

- The execution status is `completed`
- Conversation duration is greater than zero
- The agent ID matches the ABC Cleaners agent
- A confirmation status is present

The confirmation-status condition separates fully collected enquiries from sample webhooks and calls abandoned before the final confirmation step.

### 3. Prevent duplicate records

The scenario searches the lead register for the incoming Bolna execution ID.

Processing continues only when no matching execution ID exists. This prevents webhook retries or repeated deliveries from creating duplicate leads and documents.

### 4. Add the enquiry to Google Sheets

A new row is added to the lead register with:

- Execution ID
- Completion timestamp
- Caller ID
- Customer name
- Callback number
- Service type
- Full service address
- Bedrooms and bathrooms
- Cleaning frequency
- Preferred schedule
- Special instructions
- Confirmation status and correction notes
- Call summary
- Recording URL
- Transcript
- Call status and termination reason

### 5. Create a Drive call record

The scenario creates a document in Google Drive containing:

- Customer details
- Structured cleaning requirements
- Confirmation and correction information
- Call summary
- Recording link
- Transcript

The Google Sheet functions as the operational lead register, while the Drive document preserves the complete call record.

## Setup instructions

### Prerequisites

You need:

- A Bolna AI account
- A Make.com account
- A Google account with access to Drive and Sheets
- An inbound-capable phone number connected to Bolna
- Permission to create Make.com webhooks and Google connections

### 1. Import the Bolna graph agent

1. Open **Build → Graph Agent** in Bolna.
2. Create a blank graph agent.
3. Use the editor’s **Import** action.
4. Upload or paste `bolna-graph-agent.json`.
5. Review the imported nodes and transitions.
6. Configure the agent’s:
   - Response and routing models
   - Speech-to-text provider
   - Text-to-speech voice
   - Language settings
   - Call timing and silence handling
7. Run **Validate**.
8. Save the agent.

Use Bolna’s text-chat test first to verify graph routing. Then use a real call to validate speech recognition, turn detection, and voice quality.

### 2. Prepare Google Drive

Create this folder structure:

```text
ABC Cleaners
├── Cleaning Leads
└── Call Records
```

Create a Google Sheet named:

```text
ABC Cleaners – Residential Cleaning Leads
```

Rename the worksheet to `Leads` and configure the header row expected by the imported Make.com scenario.

Format phone-number columns as plain text to preserve leading plus signs and other formatting.

### 3. Import the Make.com blueprint

1. Create a new Make.com scenario.
2. Import `make-scenario-blueprint.json`.
3. Review each imported module.
4. Create or select a Custom webhook.
5. Enable API-key authentication.
6. Create a new Google connection or select an existing authorized connection.
7. Update the Google Sheets modules with:
   - Spreadsheet
   - Worksheet
   - Header configuration
8. Update the Google Drive module with the destination folder.
9. Replace the example Bolna agent ID in the scenario filter.
10. Save the scenario.

If imported webhook mappings are incomplete, provide a sample execution payload through Make’s data-structure detection or define the webhook data structure manually.

### 4. Connect Bolna to Make.com

In the Bolna agent, open **Agent Studio → Extractions**.

Configure:

- **Webhook URL:** The Make.com Custom webhook URL
- **Trigger on statuses:** `completed`
- **Call summary:** Enabled, if summaries are required
- **Custom header:**

```json
{
  "x-make-apikey": "YOUR_MAKE_WEBHOOK_API_KEY"
}
```

Save the agent after configuring the webhook.

### 5. Enable inbound calling

In **Agent Studio → Calling**:

1. Enable **Inbound Calling**.
2. Select the phone number that should answer calls.
3. Save the agent.

The selected number will now route inbound calls to the graph agent.

## Configuration checklist

Replace or configure these account-specific values during setup:

| Configuration | Where it is used |
|---|---|
| Bolna agent ID | Make.com validation filter |
| Make.com webhook URL | Bolna Extractions webhook configuration |
| Make.com webhook API key | Bolna `x-make-apikey` custom header |
| Google spreadsheet and worksheet | Search Rows and Add a Row modules |
| Google Drive destination folder | Create a File from Text module |
| Bolna inbound number | Agent Studio Calling settings |
| LLM, STT, and TTS providers | Bolna Agent setup |

Do not treat these values as application environment variables; they are platform configuration values entered in Bolna and Make.com.

## Testing checklist

### Graph testing

- The agent asks one question at a time
- Each transition fires after its required answer is provided
- Incomplete answers do not prematurely advance the conversation
- Address components are captured completely
- The agent does not request repeated phone or address confirmation
- Final read-back contains all captured values
- Correction requests reach the correction node
- Static closing nodes end the call correctly

### Integration testing

Use a sample webhook payload before running a full phone call.

Verify that:

- The webhook returns a successful response
- Make.com exposes all required payload fields
- The scenario filter accepts the test execution
- The Google Sheets row is created
- The Drive document is created
- Address components are combined correctly
- Missing optional correction notes produce blank values rather than errors

### Deduplication testing

Send the same execution ID twice.

Expected result:

- The first request creates the records
- The second request finds the existing execution ID
- No additional Sheet row or Drive document is created

Use a different execution ID for each independent test.

### Real-call testing

Complete one confirmed call and one call requiring correction.

Check:

- `node_extracted_data` in Bolna’s raw execution record
- Webhook delivery health in Bolna
- Scenario execution history in Make.com
- Stored values in Google Sheets
- Document contents in Google Drive

## Design decisions

### Post-call automation

Make.com runs after the call rather than during the conversation. This keeps external automation latency out of the caller experience and allows the scenario to process the final transcript, summary, and recording metadata.

### One field per address transition

Address collection is divided into short steps. This is more reliable than expecting a caller to provide a complete address in one uninterrupted utterance.

### Single final confirmation

Phone numbers and address components are not repeatedly confirmed in their individual collection nodes. Requiring a later “yes” response to supply an earlier extraction parameter can create confirmation loops.

### Execution-ID deduplication

The Bolna execution ID is used as the idempotency key. This provides a simple duplicate-prevention mechanism without requiring an external database.

### Separation of operational and archival records

Google Sheets stores structured, filterable lead data. Google Drive stores a readable record of the complete interaction.

## Troubleshooting

| Issue | Things to check |
|---|---|
| Postman returns “access denied from this IP” | The Make webhook IP allowlist does not include the Postman client’s public IP |
| Make does not expose Bolna fields | Detect the data structure using a representative payload or define it manually |
| Webhook succeeds but no row is created | Check status, duration, agent ID, confirmation-status filters, and duplicate detection |
| Agent repeats phone-number confirmation | Remove confirmation from the phone transition condition and confirm only in the final summary |
| Address is incomplete | Increase speech endpointing where supported and collect address components separately |
| Agent pauses after a response | Check routing decisions, missing transition parameters, transcript completeness, and LLM/TTS latency |
| Call does not end | Ensure closing nodes are static, have no outgoing transitions, and enable “End call after this message” |
| Duplicate records appear | Verify the execution-ID search, zero-results filter, and ordered scenario processing |

## Security and privacy

Before publishing or importing this project:

- Remove real API keys, webhook secrets, and authorization headers from exported files
- Replace live webhook URLs, agent IDs, spreadsheet IDs, folder IDs, and phone numbers where appropriate
- Rotate any secret that has been exposed publicly
- Do not commit Google OAuth credentials or Make.com connection credentials
- Protect the Make.com webhook with API-key authentication
- Use Bolna IP restrictions where appropriate
- Avoid storing transcripts or recordings unless they are required
- Review retention and access controls for caller names, phone numbers, addresses, recordings, and transcripts
- Adapt call-recording and data-use disclosures to applicable legal requirements

Sample caller data in documentation should remain fictional.

## Limitations

This implementation currently does not:

- Check real-time cleaner or calendar availability
- Quote prices
- Create confirmed appointments
- Process payments
- Update every structured field automatically after a correction
- Transfer calls to a human receptionist
- Synchronize enquiries with a CRM
- Send caller confirmations through SMS or email

Corrections are stored as notes for team review rather than being treated as a fully automated record-update workflow.

## Possible extensions

- Google Calendar availability checks and appointment creation
- CRM integration
- Human-agent transfer
- SMS or email enquiry confirmations
- Structured correction handling that updates individual fields
- Separate routing for abandoned or partial leads
- Automated lead notifications
- Data-retention and deletion workflows
- Enhanced monitoring and failure alerts
- Support for additional languages and service categories

## Skills demonstrated

- Conversation and graph-agent design
- Voice-agent prompt engineering
- Structured data extraction
- Webhook-based system integration
- Event filtering and idempotent processing
- Make.com scenario design
- Google Sheets data modeling
- Google Drive document automation
- Speech-turn and call-flow troubleshooting
- Privacy and credential-handling considerations
