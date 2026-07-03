# Task 3 – Integration Design

## End-to-End Integration Architecture

When a user submits the consultation form on the landing page, the process begins with client-side validation using JavaScript to ensure that all required fields are correctly entered. Once validation is successful, a `window.dataLayer.push()` event named `consultation_form_submitted` is triggered for Google Tag Manager (GTM). GTM forwards this event to Google Analytics 4 (GA4), where it is marked as a conversion. This conversion is then imported into Google Ads to optimize campaigns for completed consultation requests.

At the same time, the frontend sends the form data to a backend API endpoint. The backend securely communicates with the **HubSpot CRM API** using a Private App Access Token. Before creating a new contact, the backend searches HubSpot for an existing contact using the submitted phone number. Since HubSpot natively deduplicates contacts by email rather than phone number, this additional lookup is necessary. If a contact with the same phone number exists, the existing record is updated; otherwise, a new contact is created.

The contact record stores the following information:
- Name
- Phone Number
- Clinic Preference
- Lead Source = "Google Ads - Consultation Landing Page"
- Lead Status = "New Enquiry"

After HubSpot confirms that the contact has been successfully created or updated, the backend sends a request to the **Karix WhatsApp Business API**. Karix immediately delivers a confirmation message to the patient acknowledging receipt of the enquiry and informing them that a representative will contact them shortly.

## Biggest Failure Point

The biggest failure point is the CRM integration. If HubSpot is unavailable or returns an API error, the lead could be lost. To avoid this, the backend should temporarily store failed requests in a retry queue (for example, Redis or a database table) and automatically retry submission. All failures should be logged and trigger alerts for the technical team.

## Maintaining the 2-Minute WhatsApp SLA

The WhatsApp message should only be sent after the CRM operation succeeds. Delays may occur because of HubSpot API failures, Karix service issues, network interruptions, or backend downtime. To ensure the message is delivered within two minutes, background job processing, automatic retries with exponential backoff, health monitoring, API response logging, and real-time alerts should be implemented. Dashboards using tools such as Grafana or Datadog can monitor API latency and failed requests, allowing the team to respond quickly before the SLA is breached.


Patient

      │

      ▼

Landing Page (HTML + JavaScript)

      │

      ▼

Client-side Validation

      │

      ▼

window.dataLayer.push()

      │

      ├──────────────► Google Tag Manager

      │                     │

      │                     ▼

      │                Google Analytics 4

      │                     │

      │                     ▼

      │                Google Ads Conversion

      │

      ▼

Backend API

      │

      ▼

HubSpot CRM API

(Create / Update Contact)

      │

      ▼

Karix WhatsApp Business API

      │

      ▼

Patient receives confirmation message