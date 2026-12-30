# InkSlot · Tattoo shop booking system

A guest can choose an artist, describe a tattoo and request an appointment without creating an account. InkSlot returns a reference number so the guest can check the request later. The artist reviews the request before the appointment is confirmed.

**[Watch the system demo from 6:09](https://drive.google.com/file/d/10N98KpXb2H-LxW-LhrQ-iDdDSuI5uDhP/view?t=369s)** · [Full presentation (10:15)](https://drive.google.com/file/d/10N98KpXb2H-LxW-LhrQ-iDdDSuI5uDhP/view?usp=sharing)

![InkSlot home page with options to browse artists and track a booking](docs/screenshots/landing.jpg)

**Academic project · Source code and recorded demo**  
Natasha Kate Alavanza Leonardo · IT342 — System Integration and Architecture · Cebu Institute of Technology – University

## Inside InkSlot

The screenshots show the version presented for IT342. Select an image to see it at full size.

| 1. Explore an artist’s portfolio | 2. Choose a design size |
| --- | --- |
| [![Artist gallery with a tattoo preview and booking button](docs/screenshots/portfolio.jpg)](docs/screenshots/portfolio.jpg) | [![Design size options with Medium selected](docs/screenshots/design-size.jpg)](docs/screenshots/design-size.jpg) |

| 3. Request a date and session | 4. Review the artist’s day |
| --- | --- |
| [![Guest calendar with a morning session selected](docs/screenshots/session.jpg)](docs/screenshots/session.jpg) | [![Artist schedule with pending and confirmed appointments](docs/screenshots/artist-schedule.jpg)](docs/screenshots/artist-schedule.jpg) |

<details>
<summary>Admin view · Pricing and booking rules</summary>

The studio can set base rates by size, a daily booking limit per artist and how far ahead guests can book.

![Admin settings for tattoo pricing, daily capacity and booking window](docs/screenshots/booking-rules.jpg)

</details>

## Follow a booking through the code

| Step | Where to look | What happens |
| --- | --- | --- |
| 1. Request | [Guest booking form](web/src/features/booking/GuestBookingPage.jsx) | The guest enters contact details, a preferred time and design information, then reviews the request. |
| 2. Validate | [Request model](backend/src/main/java/com/inkslot/backend/features/booking/BookingRequest.java) and [public controller](backend/src/main/java/com/inkslot/backend/features/booking/PublicBookingController.java) | The API checks required fields and passes the request to the booking service. |
| 3. Estimate | [Booking service](backend/src/main/java/com/inkslot/backend/features/booking/BookingService.java) | The service checks the date and artist, estimates session length from size and creates a pending booking. |
| 4. Decide | [Artist view](web/src/features/booking/BookingsPage.jsx) and [artist controller](backend/src/main/java/com/inkslot/backend/features/booking/BookingController.java) | The artist can review bookings and update their status. |
| 5. Verify | [Booking tests](backend/src/test/java/com/inkslot/backend/features/booking/PublicBookingControllerTest.java) | Tests cover a successful request, a past date, a missing name and an unknown artist. |

A reference number acknowledges a request. It does **not** guarantee an available time slot. See the [booking rules](docs/requirements.md) for status transitions and scheduling limits.

## Project layout

| Component | Stack | Scope |
| --- | --- | --- |
| [Web](web/) | React 19, Vite, Axios, CSS | Artist directory, guest booking, artist and admin dashboards |
| [Backend](backend/) | Java 21, Spring Boot 3.2.3, Spring Security, JPA, PostgreSQL | REST API, authentication, booking rules and artist administration |
| [Android](mobile/InkSlotMobile/) | Kotlin, XML layouts, Retrofit | Companion client with sign-in and registration. The full booking flow is on the web. |

[Architecture](docs/architecture.md) · [Data model](docs/erd.md) · [API reference](docs/api-docs.md) · [System design document](docs/InkSlot_System%20Design%20Document.docx)

## Run locally

Start each component from the repository root in a separate terminal. Reviewing the source requires no account or database access.

### Backend

Use JDK 21 and Maven. To run the test suite with the [H2 test configuration](backend/src/test/resources/application-test.properties), run

```sh
cd backend
mvn test
```

To start the application, set the variables in [.env.example](.env.example) in your shell or IDE run configuration. Spring Boot does not automatically load a root `.env` file.

- Use an isolated, SSL-enabled PostgreSQL database for `DB_URL` (JDBC format), `DB_USERNAME` and `DB_PASSWORD`. Hibernate can update its schema on startup.
- Generate a fresh `JWT_SECRET` for local use. For example, run `openssl rand -base64 64` and keep the result private.
- Supply `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` from your own development OAuth configuration.

From the `backend` directory, run `mvn spring-boot:run`. The API base URL is `http://localhost:8080/api/v1`.

### Web

Use Node.js and npm.

```sh
cd web
npm ci
npm run dev
```

Open the URL printed by Vite, usually `http://localhost:5173`. To try a booking, use an artist listed by your local API and fictional guest details. An empty database needs an artist first. Run `npm run build` to check the production build.

### Android

Open [InkSlotMobile](mobile/InkSlotMobile/) in Android Studio with JDK 17 and SDK 34. Sync Gradle and launch an emulator running API 26 or newer. [RetrofitClient](mobile/InkSlotMobile/app/src/main/java/com/inkslot/mobile/network/RetrofitClient.kt) uses `10.0.2.2` to reach the host machine. See [ApiService](mobile/InkSlotMobile/app/src/main/java/com/inkslot/mobile/network/ApiService.kt) for the implemented calls.
