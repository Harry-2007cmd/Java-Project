# Troubleshooting

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| `Database error: Access denied for user` | Wrong MySQL username or password | Edit `src/main/resources/db.properties`, then rebuild |
| `Unknown database 'campus_parking'` | Schema not loaded | Run `src/main/resources/db/schema.sql` |
| `Communications link failure` | MySQL is not running, or the port differs | Start the MySQL service and check `db.url` |
| `MySQL JDBC driver not found on classpath` | Run without Maven's dependencies | Use `mvn exec:java` or the jar built by `mvn package` |
| `Address already in use` | Port 8080 is taken | Set the `PORT` environment variable, e.g. `9090` |
| Logged out unexpectedly | Server restarted (sessions are in memory) | Log in again |
| Demo account `faculty1` missing | Database made by an older schema | Sign up a faculty account |
| Error 1175 in MySQL Workbench | Safe update mode | Use the current `demo_data.sql`, which turns it off for itself |
