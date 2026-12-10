# analytics-tracking-demo
# Analytics Tracking Demo
A small practice project to learn web analytics tracking: JavaScript events go into a dataLayer, Google Tag Manager (GTM) picks them up, and Google Analytics 4 (GA4) receives them.

## What it does
A simple page with two buttons and one outbound link. Each click sends an event:

User click → JavaScript pushes to the dataLayer → GTM trigger fires → GTM tag sends the event → GA4

## Tools used
- HTML, CSS and plain JavaScript
- Google Tag Manager
- Google Analytics 4
- GitHub Pages (hosting)

## Tracking plan

| Event name | When it fires | Parameters | Example value |
|---|---|---|---|
| `page_view` | Page loads (Google tag) | automatic | n/a |
| `button_click` | User clicks "Add to basket" or "Subscribe" | `button_name` | `add_to_basket` |
| `outbound_link_click` | User clicks the external link | `link_url` | `https://www.tesco.com/` |

## How it is set up in GTM
For each custom event:
1. **Variable:** a Data Layer Variable that reads the parameter (for example `button_name`).
2. **Trigger:** a Custom Event trigger matching the event name.
3. **Tag:** a GA4 Event tag that sends the event and its parameter to GA4.

## How I tested it
- GTM Preview (Tag Assistant): checked the right tag fired for each event and the variable value was correct.
- Browser console: typed `dataLayer` to check one entry per click.
- Browser Network tab: filtered for `collect` to see the hit leave the page.
- GA4 Realtime: confirmed events arrived.

## Problems I fixed
- Created two GTM containers with the same name, which caused GA4's "multiple tags or containers" warning. Removed the extra one so events are not double-counted.

## What I learned
- How the dataLayer, tags, triggers and variables fit together.
- That names must match exactly between code and GTM.
- Why testing before publishing matters for data quality.

## Notes
- This is a personal learning project on a page with no personal data.
- A real site also needs cookie consent (UK GDPR). I have not implemented a consent banner here.
- Next steps: [for example: track a form submission, scroll depth, register `button_name` as a GA4 custom dimension].
