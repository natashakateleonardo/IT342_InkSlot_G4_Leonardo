# REST API

[InkSlot](../README.md) · [Booking rules](requirements.md)

Local base URL is `http://localhost:8080/api/v1`. Send JSON request bodies with `Content-Type: application/json`. For authenticated calls, send `Authorization: Bearer <token>` with the corresponding account role.

## Example guest request

Choose an artist ID from `GET /artists` and substitute a future date. All contact details below are fictional.

```http
POST /api/v1/bookings HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{
  "artistId": 1,
  "clientName": "Alex Example",
  "clientEmail": "alex@example.com",
  "clientPhone": "00000000000",
  "appointmentDate": "2030-06-12",
  "appointmentTime": "14:00",
  "approximateSize": "SMALL",
  "designPreference": "Fine-line botanical illustration",
  "additionalNotes": "Placement to be discussed"
}
```

A successful request returns HTTP 201. Save the returned reference number for `GET /bookings/status/{referenceNumber}`. The initial status is `PENDING`. The final two fields above are optional. See the [request model](../backend/src/main/java/com/inkslot/backend/features/booking/BookingRequest.java) for validation constraints.

## Routes

| Access | Method | Path | Purpose |
| --- | --- | --- | --- |
| Public | POST | `/auth/register` | Register an account |
| Public | POST | `/auth/login` | Sign in |
| Signed in | GET | `/auth/me` | Read the current account |
| Public | GET | `/artists` | Browse artists |
| Public | POST | `/bookings` | Submit a request |
| Public | GET | `/bookings/status/{referenceNumber}` | Check a request |
| Artist | GET | `/artist/bookings` | List own bookings, optionally filtered by `?status=PENDING` |
| Artist | GET | `/artist/bookings/{id}` | View one booking |
| Artist | PATCH | `/artist/bookings/{id}/status` | Change booking status |
| Admin | GET | `/admin/artists` | List artists |
| Admin | POST | `/admin/artists` | Create an artist |
| Admin | GET | `/admin/artists/{id}` | Read an artist |
| Admin | PUT | `/admin/artists/{id}` | Edit an artist |
| Admin | PATCH | `/admin/artists/{id}/status` | Change account status |
| Admin | DELETE | `/admin/artists/{id}` | Remove an artist |

## Controller sources

[Authentication](../backend/src/main/java/com/inkslot/backend/features/auth/AuthController.java) · [Directory](../backend/src/main/java/com/inkslot/backend/features/user/PublicController.java) · [Guest bookings](../backend/src/main/java/com/inkslot/backend/features/booking/PublicBookingController.java) · [Artist bookings](../backend/src/main/java/com/inkslot/backend/features/booking/BookingController.java) · [Administration](../backend/src/main/java/com/inkslot/backend/features/admin/AdminController.java)
