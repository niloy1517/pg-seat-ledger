# EventHive — Event Management & Ticket Booking System

## Project Overview

EventHive is a PostgreSQL database project designed for an event management and ticket booking platform. It stores users, events, and bookings, and answers practical questions such as which events have never received a booking, which upcoming tech events still have open seats, and how much revenue each popular event has earned.

The project demonstrates relational database design (primary keys, foreign keys, check constraints, and triggers) together with four core SQL query concepts: `INNER JOIN`, `NOT EXISTS`, filtering with `WHERE`, and aggregation with `GROUP BY` and `HAVING`.

---

## Design Considerations

- The database consists of three main tables: `users`, `events`, and `bookings`.
- One user can book the same event more than once, and one event can be booked by many users.
- User roles (`attendee`, `organizer`) and booking statuses (`confirmed`, `cancelled`) use `CHECK` constraints instead of `ENUM` types so allowed values remain flexible and easy to update later.
- A booking stores `total_price` (`price * tickets_booked`) at the time of booking. Any later change to an event's ticket price does not affect past bookings or historical revenue.
- An event's `available_seats` always stays between `0` and `total_seats` (`CHECK (available_seats BETWEEN 0 AND total_seats)`), and triggers automatically deduct seats on confirmation and restore them on cancellation.
- Organizers are restricted from booking tickets for their own events via a `BEFORE INSERT` trigger (`validate_and_process_booking`).
- Passwords are stored as hashes rather than plain text.
- Every table has `created_at` and `updated_at` timestamps populated automatically, with a `BEFORE UPDATE` trigger (`update_time`) refreshing `updated_at` whenever a row changes.
- SQL keywords are written clearly and table aliases (`u`, `e`, `b`) are used to keep queries clean and readable.

---

## Database Tables

### Users Table

Stores all platform accounts, including both attendees and event organizers.

**Attributes:**
- `id` (Primary Key, auto-generated `SERIAL`)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at` (`TIMESTAMPTZ`)

### Events Table

Stores all events created by organizers.

**Attributes:**
- `id` (Primary Key, auto-generated `SERIAL`)
- `title` (required, not unique since different events can share the same title)
- `description` (required)
- `category` (required)
- `date` (required, event start date and time with time zone)
- `location` (required)
- `total_seats` (required, must be greater than `0`)
- `available_seats` (required, stays between `0` and `total_seats`)
- `price` (required, `0.00` or more, stored with two decimal places)
- `organizer_id` (Foreign Key referencing `users(id)`)
- `created_at`, `updated_at` (`TIMESTAMPTZ`)

### Bookings Table

Stores every ticket reservation made by a user for an event, linking users and events.

**Attributes:**
- `id` (Primary Key, auto-generated `SERIAL`)
- `event_id` (Foreign Key referencing `events(id)`)
- `attendee_id` (Foreign Key referencing `users(id)`)
- `tickets_booked` (required, must be greater than `0`)
- `total_price` (required, `0.00` or more, calculated and locked at booking time)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at` (`TIMESTAMPTZ`)

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|---|---|---|
| User → Events | `1:N` | `N:1` | An organizer can run zero or more events. Each event belongs to one organizer. |
| User → Bookings | `1:N` | `N:1` | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | `1:N` | `N:1` | An event can receive zero or more bookings. Each booking is for one event. |
| Users ↔ Events (Attendance) | `M:N` | `M:N` | A user can attend many events and an event can have many attendees. The `bookings` table acts as the junction table holding ticket quantities, status, and locked prices. The organizer relationship is kept separate. |

---

## ERD

- EventHive Database ERD: https://tinyurl.com/upcf53z2

---

## `queries.sql` Explanation

All four reporting queries are placed in `queries.sql` in order, with each query clearly labelled by a comment (`-- Query 1`, `-- Query 2`, `-- Query 3`, `-- Query 4`).

### Query 1: `INNER JOIN` — Booking History

- **Requirement:** Return every booking with the attendee's name, event ID, event title, ticket quantity, original booking total, and status, ordered from lowest to highest booking ID.
- **Explanation:** The `bookings` table (`b`) is joined with `users` (`u`) on `b.attendee_id = u.id` and with `events` (`e`) on `b.event_id = e.id` using `INNER JOIN`. Because of foreign key constraints, every booking maps to a valid user and event. Both `confirmed` and `cancelled` bookings are included, and `ORDER BY b.id ASC` sorts the records from oldest to newest.

### Query 2: `NOT EXISTS` — Events with No Booking History

- **Requirement:** Find events that have never received a booking, ordered by ascending event ID.
- **Explanation:** For each event in `events` (`e`), the inner `SELECT` checks if any row exists in `bookings` (`b`) referencing `e.id`. `NOT EXISTS` returns an event only when no matching booking record is found. Because cancelled bookings remain in the table as soft-cancelled records rather than being deleted, an event whose bookings were all cancelled still has booking history and is excluded from this report.

### Query 3: `WHERE` — Available Tech Events

- **Requirement:** List tech category events that have at least one available seat and start on or after `2027-02-01 09:00:00+06`, sorted by start time and then event ID ascending.
- **Explanation:** Three conditions are combined with `AND`: `lower(category) = 'tech'`, `available_seats > 0`, and `date >= '2027-02-01 09:00:00+06'`. Events that are sold out (`available_seats = 0`) or start before the cutoff time are filtered out, and `ORDER BY date ASC, id ASC` orders the output properly.

### Query 4: `GROUP BY` and `HAVING` — Ticket Sales and Revenue

- **Requirement:** Show events with more than two confirmed bookings along with their confirmed booking count, total tickets sold, and revenue from confirmed bookings.
- **Explanation:** `WHERE b.status = 'confirmed'` filters out cancelled bookings before grouping so they do not affect ticket counts or revenue. `GROUP BY e.id` groups rows per individual event, ensuring two separate events with the same title are not merged together. `HAVING count(b.id) > 2` filters out events with two or fewer confirmed bookings after aggregation, and `ORDER BY revenue DESC, e.id ASC` ranks the highest-earning events first.

---

## Key Features

- Clean three-table relational schema with primary keys, foreign keys, and `CHECK` constraints
- Automated seat management, price locking, organizer self-booking prevention, and timestamp updates via PostgreSQL triggers
- Practical reporting queries using `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`
- Verified in PostgreSQL using the provided sample dataset and expected outputs

---

## Viva Video

- Watch Viva Presentation: `https://drive.google.com/drive/folders/1LUWU4kpkRLdhYAKvdhBWStmez2iQVq1S`

---

## Conclusion

EventHive demonstrates how a real-world event ticketing platform can be modelled cleanly in PostgreSQL using normalized tables, database-level business rules, and accurate analytical SQL queries.
