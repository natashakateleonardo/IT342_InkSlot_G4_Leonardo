# Core data model

[InkSlot](../README.md) · [Architecture](architecture.md)

The diagram shows selected fields from the JPA entities. Names follow the database column style.

```mermaid
erDiagram
    users ||--o| artist_profiles : has
    users ||--o{ bookings : receives
    users {
        bigint id PK
        string email
        string full_name
        string role
        boolean is_active
    }
    artist_profiles {
        bigint id PK
        bigint user_id FK, UK
        string bio
        int years_of_experience
        string specialties
        string profile_image_url
    }
    bookings {
        bigint id PK
        bigint artist_id FK
        string reference_number
        string client_name
        string client_email
        string client_phone
        date appointment_date
        time appointment_time
        string approximate_size
        int estimated_duration_minutes
        string status
    }
```

- [User](../backend/src/main/java/com/inkslot/backend/features/user/User.java) represents a registered account. A user can exist without an artist profile.
- [ArtistProfile](../backend/src/main/java/com/inkslot/backend/features/artist/ArtistProfile.java) links to one user through a unique `user_id`.
- [Booking](../backend/src/main/java/com/inkslot/backend/features/booking/Booking.java) links to the artist's **user ID**, not the profile ID. Each request carries its own guest contact details. The guest uses a reference number while the artist API uses the booking ID.
