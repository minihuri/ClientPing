# ClientPing

A small, responsive customer follow-up manager. This MVP runs entirely in your browser and saves customer records in local storage on the device you use. It has no server, authentication, or payment processing.

## Run locally

1. Download or clone this repository and check out the `feature/clientping-mvp` branch.
2. Open `index.html` in a current desktop or mobile browser. No build tools or package installation are required. If your browser restricts local-file storage, serve the folder with any static web server (for example, `python3 -m http.server 8000`) and open `http://localhost:8000`.

## Try it out

- The first launch includes six fictional sample customers and example follow-ups. Changes are saved automatically in local storage and remain after refresh.
- Click **Add customer** to add a record; use the pencil to edit or the delete icon to remove one. Required fields are name and interest; an entered email is validated.
- Use the status and follow-up filters, or search names and interests, on the Customers page.
- On Dashboard or Follow-ups, use **Done** / ✓ to complete a reminder. This clears its scheduled date; edit the customer to add another reminder.
- Follow-up dates are classified as overdue, due today, or upcoming using your browser's local date.
- To reset to the sample data, clear the site's local storage for ClientPing (key: `clientping_customers_v1`).

## Privacy and scope

Customer data stays in browser local storage and is not sent to a server. Anyone with access to the same browser profile can access it, so do not store sensitive or confidential information. This is a front-end MVP, not a multi-user SaaS deployment. Authentication, cloud persistence, backups, and subscription billing are intentionally out of scope.
