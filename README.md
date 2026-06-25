# GTM Tracking Demo

A hands-on demonstration of Google Tag Manager implementation for performance marketing tracking.

## Live Demo

[https://robertofernandezmartinez.github.io/gtm-demo](https://robertofernandezmartinez.github.io/gtm-demo)

## GTM Container

GTM-W5GW93M6

## What This Project Demonstrates

A static landing page with three GTM tracking events configured and verified via Tag Assistant:

### Event 1: Pageview Tracking
- **Tag:** `pageview_tracking` (Custom HTML)
- **Trigger:** All Pages
- **Purpose:** Track every page visit and push page URL and title to the dataLayer
- **dataLayer event:** `page_view`

### Event 2: CTA Click Tracking
- **Tag:** `click_cta_button` (Custom HTML)
- **Trigger:** Click on element with ID `cta-button`
- **Purpose:** Track when a user clicks the main conversion button
- **Variable used:** Click ID (built-in GTM variable)

### Event 3: Conversion Tracking
- **Tag:** `conversion_thank_you_page` (Custom HTML)
- **Trigger:** Page Path contains `thank`
- **Purpose:** Fire a conversion event when the user reaches the thank-you page after form submission
- **dataLayer event:** `conversion` with `conversion_type: form_submit`

## Why GTM

Google Tag Manager allows you to manage all tracking pixels and scripts from a single interface without modifying the web codebase on every change. Key benefits:

- Install Meta, Google Ads, TikTok pixels without touching the code
- Configure conversion events with specific triggers
- Version control and rollback — every change is versioned
- Separate marketing work from development work
- Preview and debug events before publishing via Tag Assistant

## The dataLayer

The dataLayer is the communication channel between the website and GTM. Using `dataLayer.push()` you send structured data to GTM that can be used in tags and triggers — for example, passing conversion type, transaction value, or user properties to ad platforms.

## Stack

- Google Tag Manager (GTM-W5GW93M6)
- Static HTML — GitHub Pages
- Tag Assistant for verification

## Testing

All three events verified via GTM Preview Mode and Tag Assistant:
- `pageview_tracking` — fires on every page load ✅
- `click_cta_button` — fires on Buy Now button click ✅  
- `conversion_thank_you_page` — fires on thank-you page arrival ✅