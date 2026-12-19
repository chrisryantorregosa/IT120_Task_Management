# IT 120 Final Project: Dockerized Task Management System

A web-based **Task Management System** built with **Django (Python)** and **MySQL 8.4**, containerized and orchestrated using **Docker** and **Docker Compose**.

## Features
- **Create, Read, Update, and Delete (CRUD)** tasks with title, description, priority (`Low`, `Medium`, `High`), status (`Pending`, `In Progress`, `Completed`), and due dates.
- **Task Summary Dashboard** displaying total, pending, in-progress, and completed task counts.
- **Status Filtering** to quickly filter tasks by progress state.
- **Software Design Pattern:** Implements **MVC / Django MTV (Model–Template–View)** to separate data persistence, business logic, and presentation.
- **Multi-Container Architecture:** Runs the Django web application (`web`) and MySQL 8.4 database (`db`) in isolated containers connected via Docker Compose networking with persistent volume storage (`mysql_data`).

## Prerequisites
- [Docker Desktop](https://docker.com) (with Docker Compose v2+)
- [Git](https://git-scm.com)

## How to Build and Run the Application

1. **Clone the repository:**
   ```bash
   git clone <your-github-repo-url>
   cd IT120_Task_Management
