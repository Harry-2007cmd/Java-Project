# REST API

Base URL: `http://localhost:8080`. Replies are JSON. Request bodies are flat JSON objects.
Logging in sets a `SID` cookie, which every other call (except register) needs.

## Endpoints

| Method | Endpoint | Who | Body or query |
|--------|----------|-----|---------------|
| POST | `/api/login` | anyone | `username`, `password` |
| POST | `/api/register` | anyone | `role` (STUDENT or FACULTY), `fullName`, `email`, `username`, `password`, `rollNo` (students) |
| POST | `/api/logout` | anyone | none |
| GET | `/api/me` | logged in | none |
| GET | `/api/slots` | logged in | optional `?type=CAR`, `BIKE`, `BUS` or `EV` (free slots only) |
| GET | `/api/rates` | logged in | none |
| POST | `/api/park` | student, faculty | `vehicleNumber`, `vehicleType`, optional `ownerName`, `ownerContact` |
| POST | `/api/unpark` | student, faculty | `vehicleNumber` |
| GET | `/api/locate` | student, faculty | `?vehicleNumber=PB10AB1234` |
| GET | `/api/parked` | logged in | none |
| GET | `/api/history` | logged in | optional `?limit=20` (1 to 200) |
| GET | `/api/report` | admin | none |
| GET | `/api/admin/dashboard` | admin | none |
| GET | `/api/admin/revenue` | admin | none |
| POST | `/api/admin/slots` | admin | `slotNumber`, `vehicleType`, `location` |
| DELETE | `/api/admin/slots/{id}` | admin | none |
| POST | `/api/admin/maintenance` | admin | `slotId`, `outOfService` (`"true"` or `"false"`) |

Students and faculty only see their own vehicles in `/api/parked`, `/api/history` and `/api/locate`.

## Example

```bash
# Log in and keep the session cookie
curl -c cookies.txt -d '{"username":"student1","password":"student123"}' http://localhost:8080/api/login

# Park, find and un-park a car
curl -b cookies.txt -d '{"vehicleNumber":"PB10AB1234","vehicleType":"CAR"}' http://localhost:8080/api/park
curl -b cookies.txt "http://localhost:8080/api/locate?vehicleNumber=PB10AB1234"
curl -b cookies.txt -d '{"vehicleNumber":"PB10AB1234"}' http://localhost:8080/api/unpark
```

The commands use bash quoting. On Windows, run them in Git Bash.

## Errors

Errors look like `{"error": "message"}`.

| Status | Meaning |
|--------|---------|
| 400 | Missing or invalid input |
| 401 | Not logged in, or the session ended |
| 403 | Logged in but not allowed |
| 404 | `/api/locate` found no parked vehicle |
| 405 | Wrong HTTP method |
| 409 | Breaks a rule, e.g. already parked, no free slot, username taken |
| 500 | Database or server error |
