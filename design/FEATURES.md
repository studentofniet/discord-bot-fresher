# Feature Requirements - Freshers

## MVP Features (What We Build First)

### Feature 1: Ticket System

**What it does:**
- Users click button → create ticket in private thread
- Staff claim ticket (auto-notify others it's taken)
- Staff resolves, adds rating form
- User rates staff member (1-5 stars)
- Closed ticket = data stored

**User flow:**
User creates ticket by selecting a ticket category -> Bot shows a modal for required arguments (if exists) -> Thread created in that specific category -> Specific staff gets pinged (if set) -> Staff claims and then handles it -> issue resolved now staff closes the ticket -> bot sends a last message for ticket save to mode and feedback message to (auto-save ticket transcript if enabled) -> thread archived (auto-delete after specific time as server settings, can be reopened by user/mod anytime)

**Configuration options (admin customizes):**
- Quick Automated handling
- Auto-close timeout: 24h, 48h, 72h
- Rating scale: 1-5 stars or thumbs or emoji
- Staff roles: Which roles can view and handle this ticket
- Blacklisted role: Role which can't open a ticket
- Category routing: Different channels for different ticket types

**Data stored per ticket:**
- ticket_id, created_by, claimed_by, resolved_by
- created_at, resolved_at, resolution_time_hours
- rating (1-5), category
