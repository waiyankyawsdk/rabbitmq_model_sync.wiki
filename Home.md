# RabbitMQ Integration with Odoo - Wiki

## Overview

This wiki describes how to set up and use RabbitMQ as a message queue to communicate between external applications (like Flutter mobile apps) and Odoo for real-time check-in/out attendance syncing.

## Purpose

This setup is designed to:

* Improve real-time performance for check-in/out operations.
* Ensure data is reliably passed to Odoo using RabbitMQ.
* Log and track attendance syncing operations.

---

## RabbitMQ Message Format

Odoo consumes messages from RabbitMQ with specific headers and payloads to determine whether to create or update an `hr.attendance` record.

### Headers

* `operation`: Must be either `create` or `write`.

### Payload (Message Body)

#### For Create Operation

```json
{
  "check_in": "2025-07-18 08:20:00.209000+00:00",
  "employee_id": 123
}
```

#### Required Header

```json
{
  "operation": "create"
}

```

#### For Update Operation

```json
{
  "check_out": "2025-07-18 18:15:00.000000+00:00",
  "record_id": 456
}
```

#### Required Header

```json
{
  "operation": "write"
}
```

---

## Odoo Sync Logic

1. Every message from RabbitMQ is first logged into a new model `rabbitmq.log`.
2. Based on the `operation`:

   * **Create**: Create a new `hr.attendance` record with `check_in`.
   * **Write**: Search the record with `record_id` and update its `check_out`.
3. Sync logs will capture success or failure along with response messages.

---

## Best Practices

* Always validate `employee_id` and timestamps before processing.
* Ensure that check-out messages contain a valid `record_id`.

---

## Deployment Reference

* Docker setup for RabbitMQ
* Odoo consumer script runs in a background thread.

Contact the backend team for updates to this interface or additional integration needs.
