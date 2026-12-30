# Booking rules

[InkSlot](../README.md) · [API examples](api-docs.md)

Guests choose an artist and submit a preferred date and time. The service accepts today's date or a later date. A guest can check status by reference number without signing in. Artists manage their own requests. Administrators manage artist accounts.

## How a request changes state

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> CONFIRMED
    PENDING --> CANCELLED
    CONFIRMED --> COMPLETED
    CONFIRMED --> CANCELLED
```

The artist can decline a pending request by cancelling it. Only a confirmed appointment can be marked complete. Completed and cancelled bookings have no further transitions.

## Session estimates

| Requested size | Estimated time |
| --- | --- |
| SMALL | 90 minutes |
| MEDIUM | 150 minutes |
| LARGE | 240 minutes |
| UNDECIDED | No estimate |

These estimates help an artist plan a session. The [booking service](../backend/src/main/java/com/inkslot/backend/features/booking/BookingService.java) does not guarantee that overlapping requests are prevented. Before a live rollout, add a server-side conflict check and test simultaneous requests for the same artist.

## Checks to try with fictional data

- Submit a valid request and use its reference to check for `PENDING`.
- Submit a past date and verify that the request is rejected.
- Try moving directly from `PENDING` to `COMPLETED` and verify that the status stays unchanged.
- Sign in as another artist and verify that the first artist's booking cannot be updated.

The [public booking tests](../backend/src/test/java/com/inkslot/backend/features/booking/PublicBookingControllerTest.java) cover creation and input errors. The list above also includes manual checks.
