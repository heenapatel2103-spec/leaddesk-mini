# LeadDesk Mini

LeadDesk Mini is a complete lead-capture workflow built for the Digital Heroes Full Stack Development internship task. It combines a public, conversion-focused landing page, durable lead storage, and a protected admin pipeline.

## Live Demo

- **Landing page:** [https://leaddesk-mini-heena.heena-patel-india.chatgpt.site](https://leaddesk-mini-heena.heena-patel-india.chatgpt.site)
- **Admin login:** [https://leaddesk-mini-heena.heena-patel-india.chatgpt.site/admin/login](https://leaddesk-mini-heena.heena-patel-india.chatgpt.site/admin/login)

## Test Credentials

- **Email:** `admin@leaddesk.com`
- **Password:** `LeadDesk@2026`

These credentials are provided only for assessment and demonstration purposes.

## Live Routes

- `/` - public landing page and validated lead form
- `/admin/login` - admin sign-in page
- `/admin` - authenticated lead dashboard
- `/api/admin/login` - admin login endpoint
- `/api/admin/logout` - admin logout endpoint
- `/api/leads` - lead creation, search, listing, and status-update API

## Core Features

- Public lead-capture form with name, email, budget range, and message
- Client-side and server-side validation
- Persistent Cloudflare D1 database
- Email/password admin login
- HMAC-signed, secure HTTP-only session cookie
- Search across lead name, email, and message
- New / Contacted / Closed lead-status workflow
- Optimistic status updates with rollback on failure
- Responsive and keyboard-friendly interface
- Clear loading, success, empty, and error states
- Required Digital Heroes training-task credit in the footer

## Data Model

The `leads` table contains:

| Field | Type | Purpose |
| --- | --- | --- |
| `id` | integer | Auto-incrementing primary key |
| `name` | text | Prospect name |
| `email` | text | Normalized contact email |
| `budget` | text | Selected budget band |
| `message` | text | Project brief |
| `status` | text | New, Contacted, or Closed |
| `created_at` | timestamp text | Submission time |

The public API accepts only trimmed, length-limited values. Email format and required fields are checked again on the server, so bypassing the browser form does not bypass validation.

## Authentication Approach

The admin area uses environment-managed credentials. A successful login creates an eight-hour HMAC-signed session token stored in a secure, HTTP-only, SameSite cookie.

The server verifies the session signature and expiry before rendering `/admin`. The lead-management API repeats the same authorization check before returning private lead data or changing a lead's status. Authentication is therefore enforced on the server and is not limited to hiding admin controls in the interface.

The admin credentials and session-signing secret are stored in secure deployment environment variables and are not committed to the repository. The test credentials above are provided separately for assessment access.

## API Contract

### `POST /api/leads`

Public endpoint that creates a new lead.

Example request:

```json
{
  "name": "Avery Stone",
  "email": "avery@example.com",
  "budget": "$3,000 - $7,500",
  "message": "We need a focused product launch site."
}
```

Returns:

- `201` with the saved lead when the submission is valid
- `400` when validation fails
- `500` when the lead cannot be saved

### `GET /api/leads?q=avery`

Authenticated endpoint that returns leads newest-first. The optional `q` parameter searches the lead's name, email, and message.

Returns:

- `200` with the matching leads
- `401` when no valid admin session exists

### `PATCH /api/leads`

Authenticated endpoint that updates a lead's workflow status.

Example request:

```json
{
  "id": 1,
  "status": "Contacted"
}
```

Valid status values are `New`, `Contacted`, and `Closed`.

Returns:

- `200` with the updated lead
- `400` for an invalid lead ID or status
- `401` when no valid admin session exists
- `404` when the lead does not exist

## Local Setup

### Requirements

- Node.js 22.13 or newer
- npm
- A Cloudflare-compatible environment with a D1 `DB` binding for complete local database testing

### Installation

```bash
npm install
npm run db:generate
npm run dev
```

The deployed version receives its D1 database binding and authentication credentials through secure hosting environment variables.

Required production environment variables:

```env
ADMIN_EMAIL=admin@leaddesk.com
ADMIN_PASSWORD=your-secure-password
SESSION_SECRET=your-long-random-session-secret
```

Do not commit real production passwords or session secrets to the repository.

## Design Decisions

### 1. Keep lead creation public and management protected

Asking prospects to sign in before contacting the agency would add unnecessary friction and reduce conversion. The admin pipeline contains private contact information, so reading or updating leads requires an authenticated session.

### 2. Use three explicit workflow statuses

The constrained `New`, `Contacted`, and `Closed` statuses keep the pipeline easy to understand and prevent inconsistent labels. Each state answers a clear operational question: does the lead need attention, is a conversation active, or is the opportunity finished?

### 3. Search on the server

Server-side search keeps the dashboard accurate as the dataset grows. The browser does not need to download the full database before filtering leads.

### 4. Protect the session with an HTTP-only cookie

The signed session cookie cannot be read by client-side JavaScript. Its signature and expiry are checked on the server before any private action is allowed.

## Validation and Error Handling

- Names must contain at least two characters.
- Email addresses must match a valid email format.
- A budget range is required.
- Messages must contain at least ten characters.
- Server-side input is trimmed and length-limited.
- Invalid login credentials return a generic error.
- Failed optimistic status updates are rolled back in the interface.
- Loading, empty, success, and failure states are displayed clearly.

## AI Usage Disclosure

I used AI to pressure-test the database model, validation edge cases, authentication boundaries, and responsive layout. I did not use its first output unchanged. I simplified the lead lifecycle to three meaningful states, rewrote the interface copy in my own voice, chose the green growth-grid visual direction, added server-side authorization to every private operation, and refined the error and empty states after reviewing the complete user flow.

## Walkthrough Video

- **Loom walkthrough:** [Watch the Loom walkthrough](https://www.loom.com/share/12afc40ce651411ba77a91bf179d1dca)

## Walkthrough Outline

1. Open the landing page and explain the conversion-focused hero.
2. Submit a valid lead and show the success message.
3. Open `/admin/login` and sign in with the test credentials.
4. Confirm that the submitted lead appears in the admin dashboard.
5. Search for the lead by name or email.
6. Change the status from New to Contacted and then Closed.
7. Explain the D1 data model and server-side session validation.
8. Self-critique: with another day, add pagination, lead activity history, rate limiting, and automated tests.

## Future Improvements

- Automatic lead-list refresh or real-time updates
- Pagination for larger datasets
- Lead activity and status-change audit history
- Rate limiting on public form and login endpoints
- Password rotation and multiple admin accounts
- Automated API, authentication, and end-to-end tests

## Training Task Credit

The live website includes the required footer credit:

> Built for Digital Heroes Training Task

The footer credit links to [digitalheroesco.com](https://digitalheroesco.com).
