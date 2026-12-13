# Orders API

A RESTful e-commerce API built with **FastAPI**, **PostgreSQL**, **SQLAlchemy**, and **Pydantic v2**.

The project implements user authentication, product management, and order processing with role-based access control. It is containerized using Docker Compose and deployed on AWS Lightsail.

## Features

- **User Management** — User registration and profile retrieval.
- **Authentication** — JWT-based authentication with access and refresh tokens.
- **Password Security** — bcrypt password hashing.
- **Product Management** — Product listing and lookup with pagination.
- **Order Management** — Create, retrieve, update, and delete orders.
- **Access Control** — Per-user order ownership enforcement and admin privileges.
- **Order Filtering** — Filter orders by status and product ID.
- **Database Persistence** — PostgreSQL with Docker named-volume persistence.
- **Automated Testing** — pytest suite covering authentication, permissions, and security.

## Tech Stack

| Layer | Technology |
|---|---|
| API Framework | FastAPI |
| Language | Python |
| Database | PostgreSQL 16 |
| Vector Extension | pgvector |
| ORM | SQLAlchemy |
| Data Validation | Pydantic v2 |
| Authentication | JWT, python-jose |
| Password Hashing | Passlib, bcrypt |
| Testing | pytest, HTTPX |
| Containerization | Docker, Docker Compose |
| Hosting | AWS Lightsail |

## Project Structure

```text
.
├── app/
│   ├── main.py            # FastAPI application and endpoints
│   ├── auth.py            # Password hashing and JWT utilities
│   ├── database.py        # Database engine and session management
│   ├── models.py          # SQLAlchemy database models
│   ├── schemas.py         # Pydantic schemas
│   ├── create_tables.py   # Database table initialization
│   ├── seed_tables.py     # Demo data generation
│   ├── schema.sql         # SQL schema definition
│   ├── seed.sql           # SQL seed data
│   ├── demo.py            # HTTPX usage example
│   └── tests/             # Automated tests
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
├── DEPLOY.md
└── README.md
```

## API Endpoints

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| POST | `/register` | Public | Register a new user |
| POST | `/token` | Public | Authenticate and obtain tokens |
| POST | `/refresh` | Refresh token | Obtain a new access token |
| GET | `/me` | Required | Retrieve current user profile |
| POST | `/orders` | Required | Create an order |
| GET | `/orders` | Required | List orders |
| GET | `/orders/{id}` | Required | Retrieve an order |
| PATCH | `/orders/{id}` | Required | Update an order |
| DELETE | `/orders/{id}` | Admin | Delete an order |
| GET | `/products` | Required | List products |
| GET | `/products/{id}` | Required | Retrieve a product |
| GET | `/deployment-check` | Public | Verify deployment status |

## Authentication and Authorization

The API uses OAuth2 password authentication with JWT tokens.

- **Access tokens:** Valid for 30 minutes.
- **Refresh tokens:** Valid for 7 days.
- **Password storage:** Passwords are hashed using bcrypt.

Role-based access control:

| Role | Permissions |
|---|---|
| `member` | Manage own orders |
| `customer` | Supported by the application schema |
| `admin` | Access all orders and delete any order |

Protected endpoints require a bearer token:

```http
Authorization: Bearer <access_token>
```

## Database Architecture

The application uses PostgreSQL 16 with pgvector.

Main database entities:

| Table | Description |
|---|---|
| `users` | User accounts, credentials, and roles |
| `products` | Product catalog and pricing |
| `orders` | Customer orders and order status |
| `documents` | Document records |

Order totals are calculated at query time using:

```text
quantity × current product price
```

Database persistence is managed through a Docker named volume (`orders_data`), allowing data to survive application container rebuilds and restarts.

## Deployment

The application is deployed on **AWS Lightsail** using Docker Compose.

- FastAPI runs in a Docker container.
- PostgreSQL runs in a separate Docker container.
- Docker Compose manages the application services.
- PostgreSQL data is persisted using a named volume.

For deployment architecture, server setup, deployment commands, and database persistence verification, see:

**[DEPLOY.md](DEPLOY.md)**

## Additional Documentation

- [DEPLOY.md](DEPLOY.md) — AWS Lightsail deployment process, Docker management, and database persistence verification.
- [Swagger UI](http://3.37.111.91:8000/docs) — Interactive API documentation.
