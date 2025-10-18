# Getting Started

This guide will walk you through the process of setting up and running the Queue Management System (QMS) project.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

*   [Python 3](https://www.python.org/downloads/)
*   [MySQL](https://dev.mysql.com/downloads/installer/)
*   [Git](https://git-scm.com/downloads/)

## Setup Instructions

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/foxtrot222/qms.git
    cd qms
    ```

2.  **Create and configure the `.env` file:**

    Create a file named `.env` in the root of the project directory and add the following content. 

    ```
    DB_HOST=localhost
    DB_USER=your_db_user
    DB_PASSWORD=your_db_password
    DB_NAME=qms
    SECRET_KEY=your_secret_key
    SENDGRID_API_KEY=your_sendgrid_api_key
    MAIL_DEFAULT_SENDER=your_email@example.com
    ```

3.  **Set up the database:**

    *   Start your MySQL server.
    *   Create a new database named `qms`.
    *   Import the database schema and data from the `docs/data.sql` file:

        ```bash
        mysql -u your_db_user -p qms < docs/data.sql
        ```

4.  **Install dependencies:**

    ```bash
    pip install -r requirements.txt
    ```

## Running the Applications

The QMS project consists of two separate applications:

*   **Customer-facing application:**

    ```bash
    python3 src/app.py
    ```

    This application will be accessible at `http://localhost:5000` by default.

*   **Organization-facing application:**

    ```bash
    python3 src/orgapp.py
    ```

    This application will run on the next available port after 5000.

## Default Credentials

*   **Service Provider:**
    *   **Username:** `SP001`
    *   **Password:** `password`
*   **Admin:**
    *   **Username:** `admin`
    *   **Password:** `password`
