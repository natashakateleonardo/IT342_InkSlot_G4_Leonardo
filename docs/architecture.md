# Architecture

[InkSlot](../README.md) · [API reference](api-docs.md) · [Data model](erd.md)

```mermaid
flowchart TD
    Web[React web app] -->|JSON over HTTP| API[Spring Boot REST API]
    Android[Android client] -->|Login and registration| API
    API --> Services[Feature services]
    Services --> JPA[Spring Data JPA]
    JPA --> DB[(PostgreSQL)]
```

## Where decisions happen

The [web router](../web/src/App.jsx) separates guest pages from artist and administrator views. The [Axios client](../web/src/shared/services/api.js) connects those views to the API. The [Android interface](../mobile/InkSlotMobile/app/src/main/java/com/inkslot/mobile/network/ApiService.kt) implements a smaller set of calls.

The backend groups code by [feature](../backend/src/main/java/com/inkslot/backend/features/). Two controllers share the same booking service.

- [PublicBookingController](../backend/src/main/java/com/inkslot/backend/features/booking/PublicBookingController.java) accepts guest requests and reference lookups.
- [BookingController](../backend/src/main/java/com/inkslot/backend/features/booking/BookingController.java) passes the signed-in artist's identity to the service when listing, reading or updating bookings.
- [BookingService](../backend/src/main/java/com/inkslot/backend/features/booking/BookingService.java) checks ownership for individual artist operations and enforces the [status transitions](requirements.md).

## Why guests do not need accounts

The booking stores the guest's contact details directly. Its artist ID points to a registered user. This keeps the guest flow short but makes booking records sensitive. Use synthetic data in development and review public lookup responses before deploying.
