<h1 align="center">Sensor Ingestion</h1>

<p align="center">
  Do sensor da geladeira até a fila, sem perder a leitura no caminho.
</p>

<p align="center">
  <strong>Português</strong> · <a href="README.en.md">English</a> · <a href="https://github.com/Rafael19722/omnisense">OmniSense</a>
</p>

<p align="center">
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white">
  <img alt="Gin" src="https://img.shields.io/badge/Gin-008ECF?logo=gin&logoColor=white">
  <img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white">
  <img alt="ESP32" src="https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white">
</p>

Um ESP32 mede a temperatura e envia para este serviço em Go. Ele confere o token, marca se a leitura é significativa e publica no RabbitMQ.

Esta é a **versão inicial** da ingestão do [OmniSense](https://github.com/Rafael19722/omnisense), que monitora cadeia fria. O código da plataforma atual é privado.

## Arquitetura

```mermaid
flowchart LR
    S["ESP32<br/>DS18B20 · DHT22"] -->|"POST /ingest + JWT"| G["Ingestão · Go"]
    S -.->|sem rede| F[("Memória flash")]
    F -.->|reenvia| G
    G --> Q1[["sensor_queue"]]
    G --> Q2[["sensor_queue_python"]]
```

As duas filas recebem as mesmas mensagens, uma para cada consumidor. O firmware está em [`firmware/`](firmware/pharmatrack_sensor/pharmatrack_sensor.ino).

## Decisões que podiam ter sido outras

<details>
<summary><strong>O sensor não decide o que importa</strong></summary>
<br>

O ESP32 envia tudo a cada 10 segundos. Quem marca a leitura como significativa é o serviço: a primeira do sensor, uma variação de 0,5 °C ou 5 minutos desde a última marcada. Mudar a regra não exige regravar os aparelhos.

</details>

<details>
<summary><strong>Todas as leituras vão para a fila</strong></summary>
<br>

A leitura que não é significativa também é publicada, com `isSignificant: false`. Cada consumidor escolhe o que usar.

</details>

<details>
<summary><strong>Sem rede, o sensor guarda</strong></summary>
<br>

Se o envio falha, a leitura fica na memória flash com a hora em que foi medida, e é reenviada depois. Cabem 2.000 leituras, cerca de 5 horas. Passando disso, as mais antigas são descartadas.

</details>

<details>
<summary><strong>O cliente vem do token, não do corpo</strong></summary>
<br>

O `tenant_id` sai do JWT assinado. Um sensor não consegue gravar em nome de outro cliente mudando o JSON.

</details>

## Como rodar

Você precisa de Go 1.25 e Docker.

```bash
git clone https://github.com/Rafael19722/sensor-ingestion-go.git
cd sensor-ingestion-go
docker run -d --name rabbitmq -p 5672:5672 -e RABBITMQ_DEFAULT_USER=admin -e RABBITMQ_DEFAULT_PASS=secret rabbitmq:3-alpine
```

Crie o `.env`:

```env
PORT=8080
JWT_SECRET=
RABBITMQ_URL=amqp://admin:secret@localhost:5672/
SIGNIFICANT_INTERVAL_MINUTES=5
SIGNIFICANT_DELTA_C=0.5
```

Em `JWT_SECRET`, use um valor gerado com `openssl rand -hex 32`. Quando o RabbitMQ terminar de subir:

```bash
go run .
```

## Enviando uma leitura

O token é um JWT assinado em HS256 com o `JWT_SECRET`, com o campo `tenant_id`.

```bash
curl http://localhost:8080/ingest \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"macAddress":"00:1B:44:11:3A:B7","temperature":4.5,"humidity":42,"timestamp":"2026-06-09T14:15:00Z"}'
```

Só `macAddress` e `temperature` são obrigatórios. Sem `timestamp`, vale a hora do servidor.

| Resposta | Quando |
|---|---|
| `202` | Leitura publicada nas filas |
| `400` | Corpo inválido |
| `401` | Token ausente, inválido ou sem `tenant_id` |
| `503` | Fila indisponível. O sensor guarda e tenta de novo |

`GET /health` diz se o servidor HTTP está no ar.

## O que isso não resolve

- Se a conexão com o RabbitMQ cai depois de iniciado, o serviço responde `503` até ser reiniciado, e o `/health` não acusa.
- Se só uma das filas falhar, o sensor reenvia, e a outra recebe a leitura repetida.
- A última leitura marcada fica na memória. Ao reiniciar, a próxima de cada sensor conta como significativa.
- O projeto não tem testes automatizados.

## Autor

**Rafael Rangel** · [Portfólio](https://portifolio.rafaelrangelalmeida.com/#omnisense) · [LinkedIn](https://www.linkedin.com/in/rafael-rangel1/) · [GitHub](https://github.com/Rafael19722)
