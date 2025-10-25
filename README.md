# TicketApp – Multi-Framework Frontend (HNG13 Frontend Stage 2)

## Overview
TicketApp is a consistent multi-framework ticket management web app implemented in **React**, **Vue**, and **Twig (PHP)**.  
Each implementation offers identical UI, validation, authentication simulation, and CRUD behavior.

---

## Implementations

| Framework | Folder | How to Run |
|------------|---------|------------|
| React (Vite) | `react-app/` | `cd react-app && npm install && npm run dev` |
| Vue (Vite + Pinia) | `vue-app/` | `cd vue-app && npm install && npm run dev` |
| PHP (Twig) | `twig-app/` | `cd twig-app/public && php -S localhost:8080` |

---

## Common Details
- Shared assets: `/assets`  
- Shared style: `/styles/tokens.css`
- Simulated auth: `localStorage.ticketapp_session`
- Required status values: `open`, `in_progress`, `closed`
- Max width: 1440 px, responsive on all devices
- Accessibility: semantic HTML, visible focus, color contrast OK

---

## Test Credentials
Email: demo@ticket.app
Password: Demo@1234

---

## Notes
- All three frameworks maintain identical structure, UI, and behavior.
- Each has inline error validation and toast feedback.
- Twig version stores tickets in `storage/tickets.json`.

---

## Author
**Segun Oladimeji** – HNG13 Frontend Track – Slack: @SegunO  