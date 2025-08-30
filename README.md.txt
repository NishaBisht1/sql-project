# Event RSVP Platform

A simple event management platform where users can register, create events, and RSVP with statuses (Yes/No/Maybe). Built with PostgreSQL on Supabase and a Next.js frontend deployed on Vercel.

---

## Project Overview

This project consists of two main parts:

1. **Database Schema on Supabase**  
   - Users, Events, and RSVPs tables with UUID primary keys.  
   - Referential integrity enforced with foreign keys and cascading deletes.  
   - RSVP status constrained to an ENUM type ('Yes', 'No', 'Maybe').  
   - Sample data seeded: 10 users, 5 events, 20 RSVPs.

2. **Next.js App with Supabase Backend**  
   - Lists all upcoming events.  
   - Allows logged-in users to RSVP to events with a status.  
   - Uses Supabase Auth for user authentication.  
   - Deployed on Vercel for easy access.

---

## Database Schema Design Choices

- **UUIDs for IDs:** Ensures unique identifiers across distributed systems and easier merging.  
- **Foreign Keys with ON DELETE CASCADE:** Deleting a user or event automatically removes related RSVPs, maintaining data integrity.  
- **ENUM for RSVP Status:** Restricts RSVP values to valid options, preventing invalid data.  
- **Timestamps:** `created_at` fields default to current timestamp for auditability.  
- **Unique Constraints:** Prevent duplicate RSVPs by the same user for the same event.

---

## Setup Instructions

### Supabase Database

1. Create a new project on [Supabase](https://supabase.com/).  
2. Enable the `uuid-ossp` extension.  
3. Run the provided SQL schema script to create tables and insert sample data.  
4. Note your Supabase project URL and anon/public API key for the frontend.

### Next.js App

1. Clone the GitHub repo:  
   ```bash
   git clone https://github.com/yourusername/event-rsvp-platform.git
   cd event-rsvp-platform