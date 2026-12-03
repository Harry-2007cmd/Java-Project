# Database

MySQL database `campus_parking`, created by `src/main/resources/db/schema.sql`.

## Relationships

```mermaid
erDiagram
    users |o--o{ vehicles : registers
    vehicles ||--o{ parking_records : has
    parking_slots ||--o{ parking_records : hosts
```

`parking_rates` is looked up by vehicle type and has no foreign key.

## Tables

| Table | Key | Main columns | Notes |
|-------|-----|--------------|-------|
| `users` | `user_id` | `username`, `password_hash`, `salt`, `full_name`, `role`, `email`, `roll_no` | `username`, `email` and `roll_no` are unique |
| `parking_slots` | `slot_id` | `slot_number`, `vehicle_type`, `location`, `is_occupied`, `out_of_service` | `slot_number` is unique |
| `parking_rates` | `vehicle_type` | `rate_per_hour` | one row per vehicle type |
| `vehicles` | `vehicle_id` | `vehicle_number`, `vehicle_type`, `owner_name`, `owner_contact`, `user_id` | `vehicle_number` is unique; `user_id` may be empty |
| `parking_records` | `record_id` | `vehicle_id`, `slot_id`, `entry_time`, `exit_time`, `duration_minutes`, `fee_amount` | `exit_time` is empty while the vehicle is parked |

## Scripts

| Script | Use | Effect on data |
|--------|-----|----------------|
| `db/schema.sql` | First-time setup or full reset | **Deletes all existing data** |
| `db/demo_data.sql` | Optional demo history | Replaces only its own demo rows, but also resets slot occupied flags to match open records |
| `db/migrations/migrate_signup.sql` | Manual upgrade of `users` | Keeps data; run once |
| `db/migrations/migrate_admin.sql` | Manual upgrade of `parking_slots` | Keeps data; safe to repeat |

The app applies both upgrades itself (`SchemaMigrator`), so the manual scripts are only needed
when the MySQL user is not allowed to alter tables.
