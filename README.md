# ServeEasy

An AI-agent-ready appointment booking backend for home appliance technicians. ServeEasy exposes a single task-based API that a conversational agent can call to find technician availability, book service appointments, and manage tickets. It also ships with an admin dashboard and a technician portal, both updating in real time.

## Features

- **Smart slot search:** matches technicians by skill, region, and supported appliance, then returns up to 4 free 2-hour slots.
- **Natural-language dates:** understands phrases like "tomorrow evening" or "next Friday afternoon" (via `chrono-node`), as well as `DD-MM-YYYY`. Past dates are rejected.
- **Full ticket lifecycle:** create, fetch, update, reschedule, and cancel service tickets.
- **Consistent bookings:** tickets and technician calendar entries are written together in one multi-path update, including on reschedule.
- **Admin dashboard:** live view of tickets, technicians, and today's schedule.
- **Technician portal:** technicians sign in to see and update their assigned jobs.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Node.js, Express |
| Database | Firebase Realtime Database |
| Auth | Firebase Authentication (dashboards) |
| Date parsing | chrono-node |
| Frontend | HTML, Tailwind CSS, Firebase Web SDK |

## Project Structure

```
ServeEasy/
├── index.js                      # Express server and API handler
├── package.json
├── firebase.json
├── .firebaserc
└── public/
    ├── index.html                # Admin dashboard
    └── Technician_portal.html    # Technician portal
```

## Getting Started

### Prerequisites

- Node.js 22
- A Firebase project with **Realtime Database** and **Authentication** (email/password) enabled
- A Firebase service account key (Project Settings → Service Accounts → Generate new private key)

### Installation

```bash
git clone https://github.com/Rohidhs/ServeEasy.git
cd ServeEasy
npm install
npm install express
```

### Configuration

Set the service account JSON as an environment variable. The server reads it on startup:

```bash
export FIREBASE_SERVICE_ACCOUNT_JSON='{"type":"service_account", ... }'
```

Optionally set `PORT` (defaults to `3000`).

Update the `databaseURL` in `index.js` and the `firebaseConfig` blocks in the two HTML files to point at your own Firebase project.

### Run

```bash
node index.js
```

- Admin dashboard: `http://localhost:3000/`
- Technician portal: `http://localhost:3000/Technician_portal.html`

## Database Structure

```
/technicians/{techId}
    TechName, TechPhone, TechRegion
    appliances_supported: ["AC", "WASHING MACHINE", ...]   # uppercase
    working_hours: { monday: "09:00-17:00", sunday: "none", ... }

/techniciansBySkill/{skill}/{techId}: true                  # skill is lowercase

/appointments/{YYYY-MM-DD}/{techId}/{pushId}
    start, end, ticketId

/tickets/{ticketId}                                          # e.g. SR-1735000000000
    status, createdAt, CustName, CustPhone, CustAddress,
    requestType, appliance, description, urgency,
    TechId, TechName, TechPhone, appointmentDate, appointmentTime
```

## API Reference

All requests are `POST /api/handler` with a JSON body containing a `task` field. Responses always return HTTP 200; failures are signalled with an `error` field.

### `findAvailableSlots`

```json
{
  "task": "findAvailableSlots",
  "region": "Dubai",
  "skill": "electrician",
  "appliance": "ac",
  "preferred_time_phrase": "tomorrow afternoon",
  "custPhone": "+971500000000"
}
```

Response:

```json
{
  "slots": [
    { "time": "13:00-15:00", "techId": "tech_01", "techName": "Ahmed" }
  ]
}
```

Time-of-day words in the phrase filter results: **morning** (09:00–12:00), **afternoon** (12:00–17:00), **evening** (17:00–21:00).

### `createTicket`

```json
{
  "task": "createTicket",
  "dateString": "2026-01-15",
  "slot": { "time": "13:00-15:00", "techId": "tech_01" },
  "customerInfo": { "name": "Sara", "phone": "+971500000000", "address": "Marina, Dubai" },
  "jobInfo": {
    "requestType": "Repair",
    "appliance": "AC",
    "description": "Not cooling",
    "urgency": "Normal"
  }
}
```

Response: `{ "status": "confirmed", "ticketId": "SR-..." }`

For `requestType: "Installation"`, an optional `jobInfo.modelInfo` is stored on the ticket.

### `getTicket`

```json
{ "task": "getTicket", "ticketId": "SR-1735000000000" }
```

### `updateTicket`

Simple field update:

```json
{ "task": "updateTicket", "ticketId": "SR-...", "updates": { "description": "Also leaking water" } }
```

Reschedule (moves the appointment and reassigns the technician):

```json
{
  "task": "updateTicket",
  "ticketId": "SR-...",
  "updates": {
    "reschedule": {
      "oldDate": "2026-01-15",
      "oldTechId": "tech_01",
      "newDate": "2026-01-16",
      "newSlot": { "time": "09:00-11:00", "techId": "tech_02", "techName": "Omar" }
    }
  }
}
```

### `cancelTicket`

```json
{ "task": "cancelTicket", "ticketId": "SR-..." }
```

Sets the ticket status to `Cancelled`.

## How Slot Search Works

1. The date phrase is parsed into a date, weekday, and optional time window.
2. Technicians with the requested skill are looked up, then filtered by region and supported appliance.
3. For each technician, the working hours for that weekday are compared against existing appointments to find gaps.
4. Free gaps are split into 2-hour slots, filtered by the requested time window, and the first 4 are returned.

## Known Limitations

- Slot availability is checked at search time, not re-validated inside a transaction when booking, so two simultaneous bookings for the same slot are possible.
- Service duration is fixed at 2 hours.
- Reschedule and cancel do not yet release the old appointment on cancellation.

## Roadmap

- Transactional slot locking on booking
- Configurable service duration per job type
- Customer notifications (SMS / WhatsApp)
- Role-based access for admin vs technician accounts

## License

Add a license of your choice (for example MIT) before publishing.
