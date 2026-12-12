# Running the backend with Docker Compose

From this directory, build and start the backend services and their dependencies:

```powershell
docker compose up --build
```

Set `MYSQL_ROOT_PASSWORD`, `RABBITMQ_DEFAULT_USER`, and `RABBITMQ_DEFAULT_PASS`
in the environment before starting Compose to change the local development
credentials. The defaults are intended only for local development. MySQL data is
kept in the `mysql_data` volume; the SQL scripts in
`microservices/job/database` and `database/init` run only when that volume is
initialized for the first time.

| Component | Local URL |
|---|---|
| API gateway | http://localhost:8080 |
| Eureka dashboard | http://localhost:8761 |
| Candidate service | http://localhost:8081 |
| Job service | http://localhost:8082 |
| Meeting service | http://localhost:8083 |
| Notification service | http://localhost:8084 |
| Candidature service | http://localhost:8085 |
| RabbitMQ management | http://localhost:15672 |

Services use Compose DNS names for internal dependencies. The final MySQL-backed
candidature project is used; the older `microservices/canditature` folder is an
alternative implementation with the same service name and port, so it is not
started alongside the final version.
