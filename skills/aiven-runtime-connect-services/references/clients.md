# Client configuration

Read the injected variable once at startup and pass it to the client
unchanged. The variable names below are examples; use the app's own names.

## Aiven for PostgreSQL®

- Python, psycopg: `psycopg.connect(os.environ["DATABASE_URL"])`.
- Python, SQLAlchemy 1.4 and later rejects the `postgres://` scheme. Replace
  it first: `url.replace("postgres://", "postgresql+psycopg://", 1)`.
- Node.js, `pg`: `new Pool({ connectionString: process.env.DATABASE_URL })`.
- Java, JDBC needs a `jdbc:postgresql://HOST:PORT/DATABASE` URL with a separate
  user and password. Parse the URI in the app with `java.net.URI`.

## Aiven for Valkey™

- Python: `valkey.Valkey.from_url(os.environ["VALKEY_URL"])`, or
  `redis.Redis.from_url(...)` with redis-py.
- Node.js, `redis`: `createClient({ url: process.env.VALKEY_URL })`.

The `rediss://` scheme enables TLS. A service with TLS disabled exposes a
`redis://` URI instead.

## Aiven for OpenSearch®

- Python: `OpenSearch(hosts=[os.environ["OPENSEARCH_URI"]])`.
- Node.js: `new Client({ node: process.env.OPENSEARCH_URI })`.

## Apache Kafka

Create the integration with one variable per exposed value:

```bash
avn service integration-create --project PROJECT_NAME \
  -t application_service_credential -s SERVICE_NAME -d APP_NAME \
  --user-config-json '{"service_type": "kafka", "exposed_values": {
    "bootstrap_servers": {"environment_variable_key": "KAFKA_BOOTSTRAP_SERVERS"},
    "security_protocol": {"environment_variable_key": "KAFKA_SECURITY_PROTOCOL"},
    "access_key": {"environment_variable_key": "KAFKA_ACCESS_KEY"},
    "access_cert": {"environment_variable_key": "KAFKA_ACCESS_CERT"},
    "ca_cert": {"environment_variable_key": "KAFKA_CA_CERT"}}}'
```

The key and certificates arrive as PEM strings, not file paths. Python,
confluent-kafka:

```python
config = {
    "bootstrap.servers": os.environ["KAFKA_BOOTSTRAP_SERVERS"],
    "security.protocol": os.environ["KAFKA_SECURITY_PROTOCOL"],
    "ssl.key.pem": os.environ["KAFKA_ACCESS_KEY"],
    "ssl.certificate.pem": os.environ["KAFKA_ACCESS_CERT"],
    "ssl.ca.pem": os.environ["KAFKA_CA_CERT"],
}
```

Java, kafka-clients 2.7 or later: set `ssl.keystore.type` and
`ssl.truststore.type` to `PEM`, and pass the values as `ssl.keystore.key`,
`ssl.keystore.certificate.chain`, and `ssl.truststore.certificates`.

Aiven for Apache Kafka® does not create topics on first use by default. Create
them with
`avn service topic-create SERVICE_NAME TOPIC_NAME --project PROJECT_NAME --partitions PARTITIONS --replication REPLICATION`.

## TLS

Keep TLS enabled. If a client rejects the server certificate, for example
Node.js `pg` with `self-signed certificate in certificate chain`, let the user
choose:

1. Give the client the project CA certificate from
   `avn project ca-get --project PROJECT_NAME --target-filepath ca.pem`. Aiven rotates the project CA,
   so the copy in the app must be updated.
2. For Node.js `pg`, add `uselibpqcompat=true` to the connection string in the
   app code. `sslmode=require` then encrypts without verifying the
   certificate, as with libpq clients.

## Troubleshooting

| Symptom | Fix |
|---|---|
| The app does not see the variable | Compare the name in the code with `integration-list`, then redeploy |
| `password authentication failed` | Use the injected value unchanged |
| Kafka `SSL handshake failed` | Pass the PEM strings as they are, or write them to files at startup |
| Kafka `UNKNOWN_TOPIC_OR_PARTITION` | Create the topic, as described in [Apache Kafka](#apache-kafka) |
