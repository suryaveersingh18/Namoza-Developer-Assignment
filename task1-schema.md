# Task 1 - GTM Event Schema

## OrthoNow Website Tracking Plan

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|------------|--------------|----------------|-----------------------|
| page_view | Page View | page_title, page_location, page_path | Engagement Report |
| consultation_form_view | Element Visibility | form_id, page_name, campaign | Landing Page Visitors |
| consultation_form_start | Focus Trigger | form_name, page_name, source | Started Form Audience |
| consultation_form_submitted | Form Submission | patient_name, clinic_preference, lead_source | Conversions |
| call_now_click | Click Trigger | phone_number, page_name, button_location | Call Conversions |
| whatsapp_click | Link Click | page_name, whatsapp_number, campaign | WhatsApp Audience |
| patient_guide_download | Form Submit + File Download | guide_name, page_name, user_phone | Downloads |
| clinic_page_view | Page View | clinic_name, city, page_path | Clinic Performance |
| blog_scroll_25 | Scroll Depth | article_name, scroll_percent, category | Blog Engagement |
| blog_scroll_50 | Scroll Depth | article_name, scroll_percent, category | Blog Engagement |
| blog_scroll_75 | Scroll Depth | article_name, scroll_percent, category | Blog Engagement |
| blog_scroll_100 | Scroll Depth | article_name, scroll_percent, category | Highly Engaged Users |
| cta_button_click | Click Trigger | button_text, page_name, campaign | CTA Audience |
| faq_expand | Click Trigger | question_title, page_name, faq_category | User Behaviour |

---

# Booking Funnel Tracking

The consultation booking form consists of three steps.

Step 1
- Clinic Location
- Specialty

Step 2
- Patient Name
- Phone Number
- Preferred Date

Step 3
- Booking Confirmation

Each step will push an event into the dataLayer.

---

## Step 1 JSON

```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Bengaluru",
  "specialty": "Orthopaedics"
}
```

---

## Step 2 JSON

```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "patient_details_entered",
  "patient_name": "{{patient_name}}",
  "phone_number": "{{phone_number}}",
  "preferred_date": "{{preferred_date}}"
}
```

---

## Step 3 JSON

```json
{
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "booking_id": "{{booking_id}}",
  "clinic_location": "{{clinic}}",
  "specialty": "{{specialty}}"
}
```

---

# GTM Trigger Configuration

| Step | Trigger | Action |
|------|---------|--------|
| Step 1 | Custom Event | booking_step_complete |
| Step 2 | Custom Event | booking_step_complete |
| Step 3 | Custom Event | booking_step_complete |

The front-end developer will push these events into the `window.dataLayer`.

Google Tag Manager listens for the custom event and forwards the data to Google Analytics 4.

---

# Funnel Exploration in GA4

The Funnel Exploration report will be configured as:

Landing Page

↓

Booking Step 1 Completed

↓

Booking Step 2 Completed

↓

Booking Step 3 Completed

↓

Consultation Submitted

This allows marketing teams to identify the exact step where users abandon the booking process.

---

# Google Ads Conversion

Imported Conversion:

**consultation_form_submitted**

Reason:

This event represents a completed lead and is the primary business objective of the campaign. Optimizing Google Ads using this conversion enables Smart Bidding strategies to maximize qualified consultation requests while avoiding optimization toward lower-value interactions such as button clicks or page views.