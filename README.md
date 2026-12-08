# ClientPing

A small, responsive customer follow-up manager. This MVP runs in your browser and saves customer records and completed reminder history in local storage on the device you use. It has no server, authentication, or payment processing.

## Run locally

1. Download or clone this repository and check out the `feature/clientping-mvp` branch.
2. Open `index.html` in a current desktop or mobile browser. No build tools or package installation are required. If browser local-file storage is restricted, serve the folder with `python3 -m http.server 8000` and open `http://localhost:8000`.

## Try it out

- First launch includes six fictional sample customers and example follow-ups. Changes persist after refresh in local storage.
- **Add customer** to add a record; use the pencil to edit or delete icon to remove one. Name and interest are required; an entered email is validated.
- Search by name or interest and filter by customer status or follow-up date on the Customers page.
- On Dashboard or Follow-ups, press **Done** / ✓ to complete a reminder. ClientPing records each completion (customer, scheduled date, and completion time) under `clientping_completed_followups_v1`, then clears that customer's next reminder. The Analytics completed-follow-ups metric counts these completion records, not customers with Purchased status. Reschedule by editing the customer and choosing a new date.
- Follow-up dates are classified using your browser's local date. To reset demo records, clear the `clientping_customers_v1` and `clientping_completed_followups_v1` local-storage keys for this site.

## Privacy and scope

Customer data stays in browser local storage and is not sent to a server. Anyone with access to the same browser profile can access it, so do not store sensitive or confidential information. This is a front-end MVP, not a multi-user SaaS deployment. Authentication, cloud persistence, backups, and subscription billing are intentionally out of scope.
