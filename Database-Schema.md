# Database Schema

This document outlines the database schema for the Queue Management System (QMS).

## Tables

### `admin`

Stores administrator login and configuration details.

| Column | Type | Description |
| --- | --- | --- |
| `id` | int | Primary key. |
| `name` | varchar(255) | Admin username. |
| `password` | varchar(255) | Hashed password. |
| `factor` | double | Lateness factor for queue re-ordering. |
| `latitude` | double | Latitude for location-based check-in. |
| `longitude` | double | Longitude for location-based check-in. |
| `updated_at` | timestamp | Timestamp of the last update. |
| `created_at` | timestamp | Timestamp of creation. |

### `appointment`

Manages appointment slots.

| Column | Type | Description |
| --- | --- | --- |
| `id` | int | Primary key. |
| `time_slot` | time | The time of the appointment slot. |
| `is_booked` | tinyint(1) | Flag indicating if the slot is booked (1) or not (0). |
| `token_id` | int | Foreign key referencing the `token` table. |
| `created_at` | timestamp | Timestamp of creation. |
| `updated_at` | timestamp | Timestamp of the last update. |

### `consumer`

Stores consumer details for identification.

| Column | Type | Description |
| --- | --- | --- |
| `consumer_id` | varchar(100) | The consumer's unique ID. |
| `email_id` | varchar(100) | The consumer's email address. |

### `customer`

Stores customer information.

| Column | Type | Description |
| --- | --- | --- |
| `id` | int | Primary key. |
| `name` | varchar(100) | Customer's name. |
| `consumer_id` | varchar(100) | Foreign key referencing the `consumer` table. |
| `email` | varchar(255) | Customer's email address. |
| `service_id` | int | Foreign key referencing the `service` table. |
| `token_id` | int | Foreign key referencing the `token` table. |
| `created_at` | timestamp | Timestamp of creation. |
| `updated_at` | timestamp | Timestamp of the last update. |

### `logs`

Stores logs of service durations.

| Column | Type | Description |
| --- | --- | --- |
| `id` | int | Primary key. |
| `log` | time | The duration of a completed service. |

### `otp_verification`

Stores OTPs for customer verification.

| Column | Type | Description |
| --- | --- | --- |
| `id` | int | Primary key. |
| `customer_id` | int | Foreign key referencing the `customer` table. |
| `otp_code` | varchar(6) | The OTP code. |
| `expires_at` | datetime | The expiration time of the OTP. |
| `verified` | tinyint(1) | Flag indicating if the OTP has been verified. |
| `created_at` | timestamp | Timestamp of creation. |

### `service`

Stores the different services offered.

| Column | Type | Description |
| --- | --- | --- |
| `id` | int | Primary key. |
| `name` | varchar(100) | The name of the service. |
| `created_at` | timestamp | Timestamp of creation. |
| `updated_at` | timestamp | Timestamp of the last update. |

### `service_provider`

Stores information about service providers (officers).

| Column | Type | Description |
| --- | --- | --- |
| `id` | int | Primary key. |
| `name` | varchar(100) | The service provider's name. |
| `service_id` | int | Foreign key referencing the `service` table. |
| `officerID` | varchar(50) | The service provider's unique ID. |
| `password` | varchar(255) | Hashed password. |
| `created_at` | timestamp | Timestamp of creation. |
| `updated_at` | timestamp | Timestamp of the last update. |

### `token`

Stores generated tokens.

| Column | Type | Description |
| --- | --- | --- |
| `id` | int | Primary key. |
| `value` | varchar(255) | The token value. |
| `customer_id` | int | Foreign key referencing the `customer` table. |
| `type` | enum('appointment','1','2','3') | The type of token. |
| `created_at` | timestamp | Timestamp of creation. |
| `updated_at` | timestamp | Timestamp of the last update. |

### Service-Specific Queue Tables

For each service created, a corresponding table is created to manage its queue. For example, a `Billing` service will have a `Billing` table.

| Column | Type | Description |
| --- | --- | --- |
| `id` | int | Primary key. |
| `position` | tinyint | The customer's position in the queue. |
| `token_id` | int | Foreign key referencing the `token` table. |
| `ETR` | time | Estimated time remaining. |
| `created_at` | timestamp | Timestamp of creation. |
| `updated_at` | timestamp | Timestamp of the last update. |
