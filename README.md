# EventHive: Event Booking System

## Project Overview
EventHive is a PostgreSQL database project for an event booking platform.
Organizers run events, and users book tickets for them. The database stores users, events and bookings, and answers practical questions such as which events have never been booked and how much each popular event has earned.

The project includes an entity relationship diagram (ERD) and four SQL reports that use joins, existence checks, filtering and grouping.

---

## Design Considerations
- One booking can cover several tickets, and a user can book the same event more than once.
- `total_price` is stored in each booking. It equals the number of tickets multiplied by the ticket price at the time of booking, so later price changes do not affect old bookings.
- Cancelled bookings stay in the table as history, but they are excluded from ticket sales and revenue.
- A confirmed booking reduces `available_seats`, and a cancellation restores them. Available seats always stay between zero and `total_seats`.
- Event titles are not unique, so events are always identified by `id`.
- Event dates use `TIMESTAMPTZ`, so start times are compared correctly in any time zone.
- Money is stored as `NUMERIC(10,2)` to keep exact values with two decimal places.
- Some rules involve more than one table, such as organizers not booking their own events. These need triggers or application logic and are listed on the ERD.

---

## Database Tables

All fields are required. Every table also has `created_at` and `updated_at` timestamps that are filled in automatically, and `updated_at` is refreshed whenever a row changes.

### Users Table
Stores everyone with an account.

- id (Primary Key, auto-generated)
- name
- email (unique)
- password (hashed)
- role (`attendee` or `organizer`, default `attendee`)

### Events Table
Stores the events that organizers run.

- id (Primary Key, auto-generated)
- title (not unique)
- description
- category
- date (date and time)
- location
- total_seats (greater than 0)
- available_seats (between 0 and total_seats, starts equal to total_seats)
- price (0 or more, two decimal places)
- organizer_id (Foreign Key referencing Users)

### Bookings Table
Stores every booking a user makes for an event.

- id (Primary Key, auto-generated)
- event_id (Foreign Key referencing Events)
- attendee_id (Foreign Key referencing Users)
- tickets_booked (at least 1)
- total_price (0 or more, fixed at booking time)
- status (`confirmed` or `cancelled`, default `confirmed`)

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User organizes events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User makes bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event receives bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users attend events | M:N | M:N | A user can attend many events, and an event can have many attendees. The `bookings` table connects them. |

The organizer relationship is separate from attendance. It uses `organizer_id` in the events table.

---

## ERD
[EventHive ERD](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&highlight=0000ff&edit=_blank&layers=1&nav=1&title=eventhive-erd.drawio&dark=auto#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#%7B%22pageId%22%3A%22eventhive%22%7D)

---

## Queries

All four queries are in [queries.sql](queries.sql), in order and labelled with comments.

### Query 1: Booking history
**Requirement:** Show every booking with the attendee's name and the event's title, ordered by booking ID.

**Explanation:** `INNER JOIN` connects each booking to its user through `attendee_id` and to its event through `event_id`. Cancelled bookings are included, so there is no filter on status. The total comes from the stored `total_price`, not from the current event price.

### Query 2: Events with no booking history
**Requirement:** Find events that have never received a booking.

**Explanation:** For each event, the subquery looks for any booking with that event's ID. `NOT EXISTS` keeps the event only when none is found. The status is not checked, because a cancelled booking still counts as history.

### Query 3: Available tech events
**Requirement:** Find tech events with available seats that start on or after 1 February 2027 at 09:00 in Dhaka.

**Explanation:** `WHERE` combines three conditions with `AND`: the category is `tech`, `available_seats` is above zero, and the date is on or after the cutoff. Using `>=` includes an event that starts exactly at the cutoff. Results are sorted by start time, then event ID.

### Query 4: Ticket sales and revenue
**Requirement:** Report bookings, tickets sold and revenue for events with more than two confirmed bookings.

**Explanation:** `WHERE` removes cancelled bookings before grouping. `GROUP BY` uses the event ID, so events with the same title stay separate. `COUNT` and `SUM` calculate the totals for each event, and `HAVING` keeps only events with more than two confirmed bookings. Results are sorted by revenue from highest to lowest, then by event ID.

All four queries were tested in PostgreSQL 17 with the sample data (5 users, 7 events and 15 bookings), and the results matched the expected output.

---

## Viva Video
[Viva videos: all four answers (Google Drive folder)](https://drive.google.com/drive/folders/11H7Z5_5QUADXwp1wjzxjduXcxl4H-RJI?usp=sharing)
