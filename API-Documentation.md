# API Documentation

This document provides an overview of the API endpoints available in the Queue Management System (QMS).

## Authentication

Authentication is handled through session cookies. Certain endpoints require a user or admin to be logged in.

## Endpoints

### Token Management

*   **POST /generate_token**

    *   **Description:** Generates a new token for a customer.
    *   **Request Body:** `name`, `service`, `identification`, `emailAddress` (if identification is 'email'), `consumerId` (if identification is 'consumerId').
    *   **Response:** JSON object with `success` status and the generated `token`.

*   **POST /cancel_token**

    *   **Description:** Cancels an existing token.
    *   **Request Body:** None (uses session).
    *   **Response:** JSON object with `success` status and a `message`.

### OTP and Verification

*   **POST /request_otp**

    *   **Description:** Sends an OTP to the customer's email.
    *   **Request Body:** `token`.
    *   **Response:** JSON object with `success` status and a `message`.

*   **POST /verify_otp**

    *   **Description:** Verifies the OTP entered by the customer.
    *   **Request Body:** `token`, `otp`.
    *   **Response:** JSON object with `success` status and an `action` to perform (e.g., `redirect_status`, `choose_type`).

### Status and Queue

*   **GET /get_status_details**

    *   **Description:** Retrieves the status of a verified token.
    *   **Response:** JSON object with `success` status and `details` of the token.

*   **GET /get_queue**

    *   **Description:** Retrieves the current queue for the logged-in service provider.
    *   **Response:** JSON object with `success` status and the `queue` data.

*   **GET /get_dashboard_stats**

    *   **Description:** Retrieves statistics for the service provider's dashboard.
    *   **Response:** JSON object with `success` status and `stats`.

### Appointments and Walk-ins

*   **GET /get_available_slots**

    *   **Description:** Retrieves available appointment slots.
    *   **Response:** JSON object with `success` status and available `slots`.

*   **POST /join_walkin**

    *   **Description:** Adds a customer to the walk-in queue.
    *   **Request Body:** `token`.
    *   **Response:** JSON object with `success` status and a `message`.

*   **POST /book_appointment**

    *   **Description:** Books an appointment for a customer.
    *   **Request Body:** `token`, `slot_id`.
    *   **Response:** JSON object with `success` status and a `message`.

### Service Provider Actions

*   **POST /complete_service**

    *   **Description:** Marks a service as complete.
    *   **Request Body:** `service_time`.
    *   **Response:** JSON object with `success` status.

*   **POST /call_next**

    *   **Description:** Calls the next customer in the queue.
    *   **Response:** JSON object with `success` status.

*   **POST /mark_late**

    *   **Description:** Marks the current customer as late.
    *   **Request Body:** `token_id`.
    *   **Response:** JSON object with `success` status and the `new_position`.

*   **GET /get_transfer_services**

    *   **Description:** Retrieves a list of services to which a customer can be transferred.
    *   **Response:** JSON object with `success` status and available `services`.

*   **POST /transfer_customer**

    *   **Description:** Transfers a customer to a different service queue.
    *   **Request Body:** `destination_service_id`.
    *   **Response:** JSON object with `success` status and a `message`.

### Admin Actions

*   **POST /admin/users/add**
    *   **Description:** Adds a new service provider.
*   **GET /admin/users/revoke/<user_id>**
    *   **Description:** Revokes a service provider's access.
*   **GET /admin/users/<user_id>/get**
    *   **Description:** Retrieves data for a specific user.
*   **POST /admin/users/update**
    *   **Description:** Updates a service provider's information.
*   **GET /admin/users/delete/<user_id>**
    *   **Description:** Deletes a service provider.
*   **POST /admin/services/add**
    *   **Description:** Adds a new service.
*   **GET /admin/services/delete/<service_id>**
    *   **Description:** Deletes a service.
*   **GET /admin/services/<service_id>/get**
    *   **Description:** Retrieves data for a specific service.
*   **POST /admin/services/update**
    *   **Description:** Updates a service's information.
*   **POST /admin/settings/update**
    *   **Description:** Updates system settings.
*   **POST /admin/consumers/add**
    *   **Description:** Adds a new consumer.
*   **POST /admin/consumers/update**
    *   **Description:** Updates a consumer's information.
*   **GET /admin/consumers/delete/<consumer_id>**
    *   **Description:** Deletes a consumer.
*   **GET /admin/consumers/<consumer_id>/get**
    *   **Description:** Retrieves data for a specific consumer.
