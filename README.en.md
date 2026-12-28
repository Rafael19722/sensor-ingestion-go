<h1 align="center">Sensor Ingestion</h1>

<p align="center">
  From the fridge sensor to the queue, without losing readings on the way.
</p>

<p align="center">
  <a href="README.md">Português</a> · <strong>English</strong> · <a href="https://github.com/Rafael19722/omnisense/blob/main/README.en.md">OmniSense</a>
</p>

<p align="center">
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white">
  <img alt="Gin" src="https://img.shields.io/badge/Gin-008ECF?logo=gin&logoColor=white">
  <img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white">
  <img alt="ESP32" src="https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white">
</p>

An ESP32 measures the temperature and sends it to this Go service, which checks the token, flags whether the reading is significant and publishes it to RabbitMQ.

This is the **initial version** of the ingestion service in [OmniSense](https://github.com/Rafael19722/omnisense/blob/main/README.en.md), a cold chain monitoring platform. The current platform code is private.

## Architecture

```mermaid
flowchart LR
    S["ESP32<br/>DS18B20 · DHT22"] -->|"POST /ingest + JWT"| G["Ingestion · Go"]
    S -.->|offline| F[("Flash memory")]
    F -.->|resends| G
    G --> Q1[["sensor_queue"]]
    G --> Q2[["sensor_queue_python"]]
```

Both queues receive the same messages, one for each consumer. The firmware is in [`firmware/`](firmware/pharmatrack_sensor/pharmatrack_sensor.ino).

## Decisions that could have gone another way

<details>
<summary><strong>The sensor does not decide what matters</strong></summary>
<br>

The ESP32 sends everything every 10 seconds. The service flags a reading as significant when it is the first from that sensor, differs by 0.5 °C, or comes 5 minutes after the last flagged one. Changing the rule does not mean reflashing devices.

</details>

<details>
<summary><strong>Every reading goes to the queue</strong></summary>
<br>

Readings that are not significant are published too, with `isSignificant: false`. Each consumer picks what to use.

</details>

<details>
<summary><strong>Offline, the sensor keeps the reading</strong></summary>
<br>

If sending fails, the reading stays in flash memory with the time it was measured, and is sent again later. It holds 2,000 readings, about 5 hours. Beyond that, the oldest are dropped.

</details>

<details>
<summary><strong>The tenant comes from the token, not the body</strong></summary>
<br>

The `tenant_id` comes from the signed JWT. A sensor cannot write on behalf of another tenant by changing the JSON.

</details>

## Running it

You need Go 1.25 and Docker.

```bash
git clone https://github.com/Rafael19722/sensor-ingestion-go.git
cd sensor-ingestion-go
docker run -d --name rabbitmq -p 5672:5672 -e RABBITMQ_DEFAULT_USER=admin -e RABBITMQ_DEFAULT_PASS=secret rabbitmq:3-alpine
```

Create the `.env` file:

```env
PORT=8080
JWT_SECRET=
RABBITMQ_URL=amqp://admin:secret@localhost:5672/
SIGNIFICANT_INTERVAL_MINUTES=5
SIGNIFICANT_DELTA_C=0.5
```

For `JWT_SECRET`, use a value generated with `openssl rand -hex 32`. Once RabbitMQ has finished starting:

```bash
go run .
```

## Sending a reading

The token is a JWT signed with HS256 using `JWT_SECRET`, with a `tenant_id` claim.

```bash
curl http://localhost:8080/ingest \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"macAddress":"00:1B:44:11:3A:B7","temperature":4.5,"humidity":42,"timestamp":"2026-06-09T14:15:00Z"}'
```

Only `macAddress` and `temperature` are required. Without `timestamp`, the server time is used.

| Response | When |
|---|---|
| `202` | Reading published to the queues |
| `400` | Invalid body |
| `401` | Token missing, invalid or without `tenant_id` |
| `503` | Queue unavailable. The sensor keeps the reading and retries |

`GET /health` tells whether the HTTP server is up.

## What this does not solve

- If the RabbitMQ connection drops after startup, the service returns `503` until restarted, and `/health` does not show it.
- If only one queue fails, the sensor resends, and the other one gets a duplicate reading.
- The last flagged reading is kept in memory. After a restart, the next one from each sensor counts as significant.
- The project has no automated tests.

## Author

**Rafael Rangel** · [Portfolio](https://portifolio.rafaelrangelalmeida.com/en/#omnisense) · [LinkedIn](https://www.linkedin.com/in/rafael-rangel1/) · [GitHub](https://github.com/Rafael19722)
