# Digital Heroes Submission Notes

## Suggested Google Drive folder name

`FullStackDevelopment_HeenaGirishPatel`

## Final checklist

- Live landing page URL
- Admin URL (`/admin`)
- Test credentials: `admin@leaddesk.com` / `LeadDesk@2026`
- Public GitHub repository URL
- README
- 2–3 minute Loom walkthrough URL
- AI usage disclosure

## Loom walkthrough script

Hello, I’m Heena Patel, and this is LeadDesk Mini, my Full Stack Development task.

I designed the public page around one clear goal: helping a qualified prospect submit a useful project brief without unnecessary friction. The form collects the four required fields and gives immediate client-side feedback. The same rules are enforced again by the API, because browser validation alone is not a security boundary.

When I submit a valid lead, it is stored in a D1 relational database with a default status of New. The admin route requires a real authenticated session. The API independently verifies authentication before it returns leads or changes a status, so the dashboard is not protected only at the UI level.

Inside the dashboard, leads are ordered newest-first. I can search by name, email, or message, and move a lead between New, Contacted, and Closed. I kept the lifecycle intentionally small because these three states answer the most important operational question: does this lead need attention, is a conversation active, or is the opportunity finished?

The visual system uses deep green for trust and lime for action and status feedback. I also added clear loading, empty, success, and error states, responsive behavior, and the required Digital Heroes training-task credit.

If I had another day, I would add an explicit admin email allowlist, pagination, and a lead activity log so every status change has an audit trail. Thank you.

## AI usage paragraph

I used AI to pressure-test the database model, validation edge cases, authentication boundaries, and responsive layout. I did not use its first output unchanged: I simplified the lead lifecycle to three meaningful states, rewrote the interface copy in my own voice, chose the green growth-grid direction, added server-side authorization to every private operation, and refined the error and empty states after reviewing the full user flow.

## Instagram DM

Hello Digital Heroes team,

Thank you for the opportunity. I have completed Task A and Task B for the Full Stack Development role.

Submission folder: [GOOGLE DRIVE LINK]

The folder includes the live URLs, public GitHub repository, README, Loom walkthrough, and AI usage disclosure.

Regards,  
Heena Girish Patel
