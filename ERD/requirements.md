## Database Design
1. Users:
    - user_id: Primary Key, UUID, Indexed
    - first_name: VARCHAR, NOT NULL
    - last_name: VARCHAR, NOT NULL
    - email: VARCHAR, UNIQUE, NOT NULL
    - password_hash: VARCHAR, NOT NULL
    - phone_number: VARCHAR, NULL
    - role: ENUM (guest, host, admin), NOT NULL
    - created_at: TIMESTAMP, DEFAULT CURRENT_TIMESTAMP

2. Properties:
    - property_id: Primary Key, UUID, Indexed
    - host_id: Foreign Key, references User(user_id)
    - name: VARCHAR, NOT NULL
    - description: TEXT, NOT NULL
    - location: VARCHAR, NOT NULL
    - pricepernight: DECIMAL, NOT NULL
    - created_at: TIMESTAMP, DEFAULT CURRENT_TIMESTAMP
    - updated_at: TIMESTAMP, ON UPDATE CURRENT_TIMESTAMP

3. Bookings:
    - booking_id: Primary Key, UUID, Indexed
    - property_id: Foreign Key, references Property(property_id)
    - user_id: Foreign Key, references User(user_id)
    - start_date: DATE, NOT NULL
    - end_date: DATE, NOT NULL
    - total_price: DECIMAL, NOT NULL
    - status: ENUM (pending, confirmed, canceled), NOT NULL
    - created_at: TIMESTAMP, DEFAULT CURRENT_TIMESTAMP

4. Reviews:
    - review_id: Primary Key, UUID, Indexed
    - property_id: Foreign Key, references Property(property_id)
    - user_id: Foreign Key, references User(user_id)
    - rating: INTEGER, CHECK: rating >= 1 AND rating <= 5, NOT NULL
    - comment: TEXT, NOT NULL
    - created_at: TIMESTAMP, DEFAULT CURRENT_TIMESTAMP

5. Payments:
    - payment_id: Primary Key, UUID, Indexed
    - booking_id: Foreign Key, references Booking(booking_id)
    - amount: DECIMAL, NOT NULL
    - payment_date: TIMESTAMP, DEFAULT CURRENT_TIMESTAMP
    - payment_method: ENUM (credit_card, paypal, stripe), NOT NULL

6. Message
    - message_id: Primary Key, UUID, Indexed
    - sender_id: Foreign Key, references User(user_id)
    - recipient_id: Foreign Key, references User(user_id)
    - message_body: TEXT, NOT NULL
    - sent_at: TIMESTAMP, DEFAULT CURRENT_TIMESTAMP
  <img width="786" height="669" alt="AirBnB Databse drawio" src="https://github.com/user-attachments/assets/0c3aaf74-fb79-498f-87d7-4ef189ee1983" />


