# SevaLens prototype

A no-dependency, browser-based prototype for grievance-pattern analytics and preventive-action tracking.

## Run

Open `index.html` in a modern browser. No server, package installation, or API credentials are required.

## Demo behavior

- Filter the dashboard by department and pilot district.
- Search recurring root-cause clusters.
- Review illustrative trend charts and emerging signals.
- Mark a synthetic preventive action closed; the dashboard updates locally.

All records and metrics in this prototype are fictional. The app does not connect to CM Helpline 181, store submitted data, run an NLP model, or provide operational recommendations. Replace the sample records in the `records` array in `index.html` only with department-approved, de-identified data. Before a live pilot, add authorized data access, identity redaction, role-based access, audit logging, officer review, and a documented evaluation baseline. Do not use model outputs for automated adverse action against complainants or officers.
