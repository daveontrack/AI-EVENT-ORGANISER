# AI Event Organizer — Project Overview

## What is AI Event Organizer?

AI Event Organizer is a web platform for finding, creating, and managing events.
It serves two roles in one place:

- **Attendees** discover events, register, and get a QR ticket.
- **Organizers** create events, track registrations, and check in guests.

It is built with Next.js, React, Tailwind CSS, Clerk (auth), Convex (database),
and Google Gemini (AI).

## What problem does it solve?

Organizing an event needs many tools: a page to promote it, a way to collect
registrations, tickets for entry, and a check-in list at the door. Small
organizers often stitch these together by hand. Attendees also struggle to
find events near them.

This platform puts promotion, registration, ticketing, and check-in in one
place. It also uses AI to help organizers write event details fast.

## Who are the target users?

- **Event organizers**: community leaders, meetup hosts, small businesses,
  educators, and creators who run local or online events.
- **Attendees**: people who want to find events near them by city, state,
  or category and register in a few clicks.

## What makes it different?

- **AI-assisted creation**: an organizer types one sentence and Gemini
  fills in title, description, category, capacity, and ticket type.
- **Location-based discovery**: events are grouped by city and state, with a
  "Events Near You" section based on the user's profile.
- **QR check-in**: each registration gets a unique QR code; organizers
  scan it at the door to mark attendance.
- **Organizer dashboard**: live stats on registrations, check-ins, capacity,
  revenue (for paid events), and time left, plus CSV export.
- **Freemium model**: free users can create 1 event with a default theme
  color; Pro users get unlimited events and custom theme colors.

## Platform purpose

The platform connects people who run events with people who attend them.
It removes manual work from event setup and entry, and keeps all event data
in one system.

## Main features (implemented)

### For attendees

- Browse featured, local, and popular events across India.
- Filter events by category or by city and state.
- View event details: date, time, location, price, capacity, organizer.
- Register for an event with name and email.
- Receive a QR ticket and view it in "My Tickets".
- Cancel a registration.
- Onboarding that saves city, state, country, and at least 3 interests.

### For organizers

- Create events with title, description, category, dates, times, location,
  capacity, ticket type, cover image, and theme color.
- Generate event details with AI from a short prompt.
- Pick a cover image from Unsplash.
- Manage created events in "My Events".
- Open an event dashboard with:
  - Capacity, checked-in count, check-in rate, revenue, time left.
  - Attendee list with search and tabs (all, checked in, pending).
  - QR scanner to check in attendees on the day of the event.
  - CSV export of registrations.
- Delete an event and its registrations.

### Shared

- Sign in and sign up with Clerk.
- Dark/light friendly UI with Tailwind and shadcn/ui components.

## Future / planned (hints in the code)

- Pro plan billing for unlimited events and custom theme colors (upgrade
  modal and Clerk PricingTable already wired up).
- Online event support is in the data model; UI flow may expand.
- Paid events currently collect payment offline; online payment is not
  implemented yet.
- Search by event title exists in the backend; a global search UI may follow.

## Tech stack

- Frontend: Next.js 16, React 19, Tailwind CSS 4, shadcn/ui (Radix).
- Backend: Convex (database and server functions).
- Auth: Clerk.
- AI: Google Gemini (gemini-2.0-flash).
- Images: Unsplash API.
- QR: react-qr-code and html5-qrcode.
