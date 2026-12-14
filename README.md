# devops-capstone-project

[![Python 3.9](https://img.shields.io/badge/Python-3.9-green.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## Overview

This project is an Account Management Microservice developed as part of the IBM DevOps and Software Engineering Professional Certificate.

The application is built with Python and Flask, using PostgreSQL for data persistence. It provides RESTful API endpoints for managing customer accounts, including creating, retrieving, updating, listing, and deleting accounts.

The project applies software development and DevOps practices, including automated testing, containerization, and continuous integration and deployment.

## Technologies

- Python
- Flask
- PostgreSQL
- SQLAlchemy
- Pytest
- Docker
- Kubernetes
- Tekton
- Git and GitHub

## Installation and Setup

Clone the repository:

```bash
git clone [<repository-url>](https://github.com/ShamsudeenLawal/devops-capstone-project)
cd devops-capstone-project
```

Create and activate a virtual environment:

```bash
python -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the PostgreSQL database and required environment variables.

## Running Tests

```bash
pytest
```

## License

This project is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.
