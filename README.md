# Mini Ticket Tracker

A simple ticket management application built with **Python, FastAPI, SQLite, and Streamlit**.

This project allows users to create tickets, view all tickets, and update their status through a web interface.

## User Interface

The application includes a Streamlit-based graphical user interface (GUI).

Users can:
- Create new tickets by entering a title, description, and priority.
- View all existing tickets.
- Check ticket details and current status.
- Change ticket status from `open` to `in_progress` or `done`.

The Streamlit frontend communicates with the FastAPI backend using HTTPX.

## Features


Create tickets with a title, description, and priority.

View all available tickets.

Update ticket status and priority through the API.

Manage ticket statuses: open, in_progress, and done.

Validate ticket titles and priorities.

Handle errors, including requests for tickets that do not exist.

Store ticket records in an SQLite database.

Interactive GUI built with Streamlit.

Automated API testing using Pytest.

Graphical User Interface (GUI)

The application includes a user-friendly interface developed with Streamlit.

1. Create New Ticket

Users can create a ticket by providing:

Title: A short description of the issue.

Description: Additional details about the issue.

Priority: Select low, medium, or high.

After clicking the Create Ticket button, the ticket is submitted to the FastAPI backend and stored in the SQLite database.

2. View All Tickets

The GUI displays all created tickets, including:

Ticket ID

Ticket title

Priority

Current status

Description

3. Update Ticket Status

Users can change the status of an existing ticket using a dropdown menu.

Available statuses:

open

in_progress

done

Clicking the Update Status button sends a PATCH request to the backend. The interface refreshes to display the updated status.

Application Workflow

The user interacts with the Streamlit GUI.

HTTPX sends HTTP requests to the FastAPI backend.

FastAPI processes requests and validates input using Pydantic schemas.

The database module performs operations on the SQLite database.

The API returns the response to the Streamlit interface.

The GUI displays the latest ticket information.

## Technologies Used

- Python
- FastAPI
- SQLite
- Streamlit
- Pydantic
- HTTPX
- Pytest

## Project Structure

```text
ticket-tracker/
│
├── app/
│   ├── __init__.py
│   ├── db.py
│   ├── main.py
│   └── schemas.py
│
├── tests/
│   └── test_tickets.py
│
├── ui/
│   └── streamlit_app.py
│
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/maazkhan872/ticket-tracker.git
cd ticket-tracker
```

### 2. Create a virtual environment

**Windows:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file by copying `.env.example` and keep the same variable names.

### 5. Run the FastAPI backend

```bash
uvicorn app.main:app --reload
```

API documentation:

http://127.0.0.1:8000/docs

### 6. Run the Streamlit frontend

Open another terminal, activate the virtual environment, and run:

```bash
python -m streamlit run ui/streamlit_app.py
```

Open the application at:

http://localhost:8501

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check API health |
| POST | `/tickets` | Create a ticket |
| GET | `/tickets` | Retrieve all tickets |
| PATCH | `/tickets/{ticket_id}` | Update ticket status or priority |

## Run Tests

```bash
python -m pytest -v
```

All 5 implemented tests pass.

## Author

**Maaz Khan**

GitHub: https://github.com/maazkhan872
