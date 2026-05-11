# WordPress Docker Setup

Professional local development setup for WordPress using Docker Compose, Nginx, MySQL, and phpMyAdmin.

## Overview

This environment provides:

- A containerized WordPress application
- Nginx as the public web entrypoint
- MySQL as the database
- phpMyAdmin for database management
- Persistent local storage for site files and database data

## Tech Stack

- WordPress: wordpress:6.9.4-php8.4-apache
- Nginx: nginx:stable-alpine
- MySQL: mysql:8.0
- phpMyAdmin: phpmyadmin/phpmyadmin

## Project Layout

```text
.
├── .env
├── .env.example
├── docker-compose.yml
├── nginx.conf
├── README.md
└── wordpress/
    ├── wp-content/
    │   └── themes/
    │       └── your-theme/
    └── mysql_data/
```

## Prerequisites

- Docker Desktop or Docker Engine with Compose plugin
- Git
- Two available local ports (one for WordPress, one for phpMyAdmin)

Verify Docker installation:

```bash
docker --version
docker compose version
```

## Quick Start

1. Create your environment file:

```bash
cp .env.example .env
```

2. Configure environment variables in .env:

```env
WORDPRESS_PORT=8080
PHPMYADMIN_PORT=8081
WORDPRESS_DEBUG=1

MYSQL_ROOT_PASSWORD=rootpassword
MYSQL_DATABASE=wordpress
MYSQL_USER=wp_user
MYSQL_PASSWORD=wp_password
```

3. Start all services:

```bash
docker compose up -d
```

4. Confirm service status:

```bash
docker compose ps
```

5. Open in browser:

- WordPress: http://localhost:8080
- phpMyAdmin: http://localhost:8081

If you use different ports in .env, replace 8080 and 8081 accordingly.

## Environment Variables

| Variable            | Purpose                                      |
| ------------------- | -------------------------------------------- |
| WORDPRESS_PORT      | Public local port for Nginx and WordPress    |
| PHPMYADMIN_PORT     | Public local port for phpMyAdmin             |
| WORDPRESS_DEBUG     | Enables WordPress debug mode for development |
| MYSQL_ROOT_PASSWORD | MySQL root password                          |
| MYSQL_DATABASE      | Default database name                        |
| MYSQL_USER          | Application database user                    |
| MYSQL_PASSWORD      | Application database password                |

## Daily Commands

Start services:

```bash
docker compose up -d
```

Stop services:

```bash
docker compose down
```

Restart services:

```bash
docker compose restart
```

View logs for all services:

```bash
docker compose logs -f
```

View logs for specific services:

```bash
docker compose logs -f nginx app mysql
```

## Theme Development

Typical custom theme location:

```text
wordpress/wp-content/themes/your-theme/
```

Common files:

- style.css
- functions.php
- front-page.php
- header.php
- footer.php
- template-parts/sections/

Theme and PHP changes are reflected immediately because the WordPress directory is bind-mounted.

## Persistence and Reset

Persistent paths:

- WordPress files: ./wordpress
- MySQL data: ./wordpress/mysql_data

This data remains after docker compose down.

Full reset including volumes:

```bash
docker compose down -v
```

Use full reset only when you intentionally want a clean database and fresh setup.

## Troubleshooting

### Port conflict

Symptoms: startup fails with port binding errors.

Fix:

1. Update WORDPRESS_PORT or PHPMYADMIN_PORT in .env.
2. Restart the environment.

```bash
docker compose down
docker compose up -d
```

### Database connection errors

Symptoms: WordPress cannot connect to MySQL.

Checks:

- .env values are populated
- mysql service is running
- MySQL credentials match WordPress database settings

Inspect logs:

```bash
docker compose logs -f mysql app
```

### 502 or gateway issues via Nginx

Inspect Nginx and WordPress service logs:

```bash
docker compose logs -f nginx app
```

## Security Guidance

- Intended for local development use
- Do not publish these services directly to the internet
- Use strong credentials in shared environments

## License

Add a license file if this setup will be distributed outside your local environment.
