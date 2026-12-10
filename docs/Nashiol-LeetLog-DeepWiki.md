# 1-Overview

# Overview
Relevant source files
- [.env.sample](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/.env.sample)
- [.gitignore](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/.gitignore)
- [README.md](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1)
- [jobs/forms.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/forms.py)
- [jobs/templates/jobs/edit.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/templates/jobs/edit.html)
- [jobs/templates/jobs/new.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/templates/jobs/new.html)
- [leetlog/settings.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py)
- [leetlog/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/urls.py)
- [requirements.txt](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/requirements.txt)
- [static/images/Screenshot1.png](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/images/Screenshot1.png)
- [static/images/Screenshot2.png](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/images/Screenshot2.png)

LeetLog is a full-stack web application designed to help developers track, review, and master coding interview preparation [README.md1-5](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L1-L5) It provides a comprehensive tracking ecosystem across five distinct technical domains—LeetCode problems [README.md12](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L12-L12) Data Structures & Algorithms (DSA) study sessions [README.md14](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L14-L14) interview questions [README.md15](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L15-L15) open-ended coding challenges [README.md16](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L16-L16) and system design concepts [README.md17](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L17-L17)—alongside a dedicated job application tracker [README.md18](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L18-L18) and a built-in Spaced Repetition System (SRS) powered by the SM-2 algorithm [README.md5-13](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L5-L13)

## System Architecture and Tech Stack

LeetLog is built on a robust modern Python and Django stack, combining server-rendered Django templates with utility-first CSS and rich-text editing capabilities. The application uses Django 6.0 as its core backend framework [README.md:29] and supports both PostgreSQL (via `psycopg2-binary`) and SQLite for data persistence [README.md:30] configured in `leetlog/settings.py`[leetlog/settings.py85-97](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L85-L97) Static asset delivery in production is handled by WhiteNoise [README.md:36] through `whitenoise.middleware.WhiteNoiseMiddleware`[leetlog/settings.py52](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L52-L52) while WSGI deployment relies on Gunicorn [README.md:35] pointing to `leetlog.wsgi.application`[leetlog/settings.py79](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L79-L79)

[Flowchart Diagram]

Sources: [README.md25-37](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L25-L37)[leetlog/settings.py50-97](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L50-L97)

## Modular Django App Layout

The codebase follows a modular Django application architecture, isolating distinct domain logic into self-contained apps registered under `INSTALLED_APPS` in `leetlog/settings.py`[leetlog/settings.py27-44](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L27-L44) Cross-cutting concerns such as user authentication reside in the `users` app [README.md:158], while the aggregation layer and global search are handled by the `dashboard` app [README.md:159]. Tagging and folder organization are decoupled into a dedicated `tags` app [README.md:163] that provides polymorphic M2M relations across all domain models [README.md:19].

[Flowchart Diagram]

Sources: [README.md148-170](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L148-L170)[leetlog/settings.py27-44](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L27-L44)

## Child Pages & Navigation

This wiki is organized hierarchically. For detailed technical specifications, implementation guides, and code walkthroughs, refer to the following child pages:

- **[Getting Started & Configuration](/Nashiol/LeetLog/1.1-getting-started-and-configuration)** — Covers environment variable setup via `.env.sample`, `leetlog/settings.py` structure, third-party package dependencies in `requirements.txt`, Docker deployment configurations, and `manage.py` operational commands.
- **[URL Routing and Project Structure](/Nashiol/LeetLog/1.2-url-routing-and-project-structure)** — Details root `urlpatterns` in `leetlog/urls.py`, per-app URL namespaces, dashboard redirection logic, and static/media file serving under `DEBUG` mode.

Sources: [README.md38-170](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L38-L170)[leetlog/urls.py1-22](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/urls.py#L1-L22)

---

# 1.1-Getting-Started-&-Configuration

# Getting Started & Configuration
Relevant source files
- [.env.sample](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/.env.sample)
- [.gitignore](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/.gitignore)
- [README.md](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1)
- [leetlog/__init__.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/__init__.py)
- [leetlog/asgi.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/asgi.py)
- [leetlog/settings.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py)
- [leetlog/wsgi.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/wsgi.py)
- [manage.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/manage.py)
- [requirements.txt](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/requirements.txt)
- [static/images/Screenshot1.png](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/images/Screenshot1.png)
- [static/images/Screenshot2.png](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/images/Screenshot2.png)

## Purpose and Scope

This page provides technical details on configuring, running, and deploying LeetLog. It covers environment variable management via python-decouple, the structure of `leetlog/settings.py`, python dependencies, deployment configuration using Docker, Gunicorn, and WhiteNoise, and the usage of Django's `manage.py` administrative commands.

---

## 1. Environment Variables and `.env.sample`

LeetLog uses `python-decouple` to separate configuration from code, loading environment variables from an `.env` file or the system environment. The template for required configuration is defined in `.env.sample`.

The environment configuration dictates security keys, debug flags, host allowances, and PostgreSQL connection parameters.

| Variable | Description | Default / Example |
| --- | --- | --- |
| `SECRET_KEY` | Cryptographic signature key for Django security. | `your-secret-key-here` [`-env.sample:1-1`] |
| `DEBUG` | Enables or disables Django debug mode. Must be `False` in production. | `False` [`-env.sample:2-2`] |
| `ALLOWED_HOSTS` | Comma-separated list of host/domain names that the site can serve. | `localhost,127.0.0.1` [`-env.sample:3-3`] |
| `SUPABASE_DB_NAME` | PostgreSQL database name. | `your-db-name` [`-env.sample:6-6`] |
| `SUPABASE_DB_USER` | PostgreSQL database user. | `your-db-user` [`-env.sample:7-7`] |
| `SUPABASE_DB_PASSWORD` | PostgreSQL database password. | `your-db-password` [`-env.sample:8-8`] |
| `SUPABASE_DB_HOST` | PostgreSQL server hostname or IP. | `your-db-host` [`-env.sample:9-9`] |
| `SUPABASE_DB_PORT` | PostgreSQL database port. | `5432` [`-env.sample:10-10`] |

Sources: [.env.sample1-10](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/.env.sample#L1-L10)[README.md60-70](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L60-L70)

---

## 2. Django Settings Structure (`settings.py`)

The project core configuration is located in `leetlog/settings.py`. It integrates application-specific modules, database connections, and middleware.

### Key Settings Highlights

- **Secret Key & Debug**: Loaded via `decouple.config` with a secure fallback for development [leetlog/settings.py13-15](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L13-L15)
- **Installed Apps**: Registers Django built-ins alongside LeetLog's modular domain apps (`users`, `dashboard`, `leetcode`, `dsa`, `jobs`, `tags`, `interview_questions`, `coding_questions`, `system_design`) [leetlog/settings.py27-44](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L27-L44)
- **Authentication**: Sets `AUTH_USER_MODEL = 'users.User'`[leetlog/settings.py151](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L151-L151) to utilize the custom email-based user model, alongside routing definitions for `LOGIN_URL`, `LOGIN_REDIRECT_URL`, and `LOGOUT_REDIRECT_URL`[leetlog/settings.py46-48](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L46-L48)
- **Database Engine**: Configured to connect to PostgreSQL using parameters from environment variables with required SSL modes (`sslmode: require`) [leetlog/settings.py85-97](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L85-L97) An alternative SQLite configuration block is provided for local testing without Postgres [leetlog/settings.py99-104](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L99-L104)
- **Static and Media Files**: Defines `STATIC_ROOT` pointing to `BASE_DIR / 'staticfiles'`[leetlog/settings.py142](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L142-L142) and `MEDIA_ROOT` pointing to `BASE_DIR / 'media'`[leetlog/settings.py149](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L149-L149)

Sources: [leetlog/settings.py1-153](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L1-L153)

---

## 3. Python Dependencies (`requirements.txt`)

LeetLog's execution environment relies on specific package versions managed in `requirements.txt`.

```
asgiref==3.12.1
Django==6.0.7
gunicorn==23.0.0
psycopg2-binary==2.9.12
python-decouple==3.8
sqlparse==0.5.5
tzdata==2026.3
whitenoise==6.9.0
```

- **`Django==6.0.7`**: The core web framework [requirements.txt2](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/requirements.txt#L2-L2)
- **`gunicorn==23.0.0`**: Production WSGI application server [requirements.txt3](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/requirements.txt#L3-L3)
- **`psycopg2-binary==2.9.12`**: PostgreSQL database adapter for Python [requirements.txt4](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/requirements.txt#L4-L4)
- **`python-decouple==3.8`**: Parser for `.env` configuration management [requirements.txt5](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/requirements.txt#L5-L5)
- **`whitenoise==6.9.0`**: Static file serving middleware allowing the app to serve its own static files [requirements.txt8](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/requirements.txt#L8-L8)

Sources: [requirements.txt1-8](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/requirements.txt#L1-L8)

---

## 4. Deployment Architecture (Docker, Gunicorn, WhiteNoise)

LeetLog uses Gunicorn as its WSGI server combined with WhiteNoise middleware to handle static files directly within the application process, simplifying containerized deployments.

```

```

### WSGI Entrypoint

The WSGI application instance is initialized in `leetlog/wsgi.py`, pointing Django to `leetlog.settings`[leetlog/wsgi.py10-16](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/wsgi.py#L10-L16)

### WhiteNoise Integration

`WhiteNoiseMiddleware` is positioned immediately after `SecurityMiddleware` in the `MIDDLEWARE` stack [leetlog/settings.py51-52](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L51-L52) This enables compressed, cache-optimized static file delivery without relying on an external web server like Nginx in simpler container deployments.

Sources: [leetlog/settings.py50-59](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/settings.py#L50-L59)[leetlog/wsgi.py1-16](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/wsgi.py#L1-L16)[README.md35-36](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L35-L36)

---

## 5. Administrative Commands (`manage.py`)

Django's command-line utility `manage.py` is the entry point for executing database migrations, user management, and running the local development server.

```

```

### Common `manage.py` Operations

- **Run Development Server**:

```
python manage.py runserver
```

Starts the lightweight development WSGI server on `localhost:8000`[README.md143](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L143-L143)
- **Apply Database Migrations**:

```
python manage.py migrate
```

Synchronizes the database state with model definitions [README.md141](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L141-L141)
- **Create Superuser**:

```
python manage.py createsuperuser
```

Interactively provisions an administrative account for the custom user model [README.md83-84](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L83-L84)[README.md142](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L142-L142)
- **Interactive Shell**:

```
python manage.py shell
```

Opens an interactive Python prompt initialized with the Django project environment [README.md92](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L92-L92)

Sources: [manage.py1-22](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/manage.py#L1-L22)[README.md82-93](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L82-L93)[README.md141-144](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/README.md?plain=1#L141-L144)

---

# 1.2-URL-Routing-and-Project-Structure

# URL Routing and Project Structure
Relevant source files
- [coding_questions/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/admin.py)
- [coding_questions/migrations/0001_initial.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/migrations/0001_initial.py)
- [coding_questions/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/urls.py)
- [dashboard/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dashboard/urls.py)
- [jobs/forms.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/forms.py)
- [jobs/templates/jobs/edit.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/templates/jobs/edit.html)
- [jobs/templates/jobs/new.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/templates/jobs/new.html)
- [leetcode/migrations/0001_initial.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/migrations/0001_initial.py)
- [leetcode/sm2.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/sm2.py)
- [leetcode/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/urls.py)
- [leetlog/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/urls.py)
- [static/css/search.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/search.css)
- [static/css/settings.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/settings.css)
- [system_design/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/urls.py)
- [tags/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/urls.py)

This page documents the URL routing architecture and project layout of the LeetLog application. It covers the root URL dispatcher configuration, per-app URL namespaces, the root redirect mechanism targeting the dashboard, and conditional media file serving in development (`DEBUG` mode).

---

## Root URL Configuration and Dispatch

LeetLog manages all incoming HTTP requests via a centralized root URLconf defined in `leetlog/urls.py`. The root configuration imports individual app routing modules using `include()` and registers standard Django administration and media serving handlers [leetlog/urls.py1-22](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/urls.py#L1-L22)

[Flowchart Diagram]

Sources: `leetlog/urls.py:7-23`

---

## Per-App URL Namespaces and Routing Patterns

Each modular domain application within LeetLog maintains its own `urls.py` file, defining an `app_name` for namespaced URL reversal (e.g., `{% url 'leetcode:list' %}`).

The core feature apps structure their URL patterns using standard CRUD operations and UUID primary keys (`<uuid:pk>/`). For example, the LeetCode tracker module defines routing for listing, creation, viewing details, editing, deletion, and SM-2 spaced repetition reviews [leetcode/urls.py1-14](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/urls.py#L1-L14) Similarly, dashboard, coding questions, and system design expose distinct namespaced route collections [dashboard/urls.py1-11](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dashboard/urls.py#L1-L11)[coding_questions/urls.py1-13](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/urls.py#L1-L13)[system_design/urls.py1-13](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/urls.py#L1-L13)

[Flowchart Diagram]

Sources: `dashboard/urls.py:1-11`, `leetcode/urls.py:1-14`, `coding_questions/urls.py:1-13`, `system_design/urls.py:1-13`

---

## Root Redirect and DEBUG Media Serving

When a user visits the application root (`/`), the dispatcher uses Django's `RedirectView` to issue a permanent or temporary redirection to the named URL pattern `dashboard:dashboard`[leetlog/urls.py8](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/urls.py#L8-L8)

Additionally, when `settings.DEBUG` is set to `True`, the root URLconf appends media routing rules using Django's `static()` utility. This instructs the development server to serve user-uploaded files from `settings.MEDIA_ROOT` via `settings.MEDIA_URL`[leetlog/urls.py21-22](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetlog/urls.py#L21-L22)

[Flowchart Diagram]

Sources: `leetlog/urls.py:7-23`

---

# 2-Core-Domain-Architecture

# Core Domain Architecture
Relevant source files
- [dsa/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/admin.py)
- [dsa/migrations/0001_initial.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/migrations/0001_initial.py)
- [dsa/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py)
- [dsa/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/urls.py)
- [dsa/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/views.py)
- [jobs/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/admin.py)
- [jobs/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/models.py)
- [jobs/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/views.py)
- [leetcode/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/admin.py)
- [leetcode/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/models.py)
- [leetcode/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/views.py)

## Purpose and Scope

This page outlines the shared structural patterns, data modeling conventions, and security primitives used across all feature apps in LeetLog. Rather than duplicating logic, every domain model (such as job applications, LeetCode problems, and DSA concepts) implements a consistent set of Django design patterns: UUID primary keys, user-scoped querysets, function-based views secured by `@login_required`, custom `ModelForm` integrations, and Many-to-Rely tag associations.

For implementation details on specific subsystems, refer to the child pages:

- Users and Authentication: See [Users and Authentication](/Nashiol/LeetLog/2.1-users-and-authentication)
- Tags and Folders: See [Tags and Folders](/Nashiol/LeetLog/2.2-tags-and-folders)
- Database Models and Migrations: See [Database Models and Migrations](/Nashiol/LeetLog/2.3-database-models-and-migrations)

---

## Shared Architectural Patterns

LeetLog enforces consistency across its feature apps through a repeatable set of architectural rules.

1. **UUID Primary Keys**: All domain models avoid auto-incrementing integer IDs in favor of non-sequential UUIDs to prevent enumeration and support distributed creation. This is implemented via `models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)`.
2. **User-Scoped Querysets**: Data isolation is strictly maintained at the view layer. Every list and mutation view filters or retrieves objects strictly against `request.user`.
3. **Login-Required Function-Based Views (FBVs)**: All operational endpoints are protected using Django's `@login_required` decorator rather than class-based view mixins, keeping view logic transparent and procedural.
4. **ModelForms and `commit=False`**: Form handling consistently captures `request.POST`, validates input, assigns ownership via `form.save(commit=False)`, and flushes many-to-many relationships using `form.save_m2m()`.
5. **Cross-App Tagging**: Every primary tracking model includes a Many-to-Many relation to the central `tags` app, enabling unified categorization.

```

```

Sources: `jobs/models.py:51-55`, `jobs/views.py:12-15`, `leetcode/models.py:46-46`, `dsa/views.py:12-15`

---

## Request Lifecycle and Security Bridge

When a user interacts with any feature app, the request passes through authentication boundaries and user-scoping filters before touching the database. The diagram below maps natural language concepts to their concrete code entities during a standard list or detail request.

```

```

Sources: `jobs/views.py:12-32`, `jobs/models.py:7-90`

---

## Child Domain Pages

For granular technical documentation, explore the following child pages:

1. **[Users and Authentication](/Nashiol/LeetLog/2.1-users-and-authentication)** — Covers the custom email-based User model, the custom `UserManager`, signup, login, logout views, and account management forms.
2. **[Tags and Folders](/Nashiol/LeetLog/2.2-tags-and-folders)** — Details the `TagFolder` and `Tag` models, color presets, uniqueness constraints, and how tags attach to every domain model across LeetLog.
3. **[Database Models and Migrations](/Nashiol/LeetLog/2.3-database-models-and-migrations)** — Comprehensive catalog of all database models, database constraints, and migration histories (including cross-app M2M additions).

---

# 2.1-Users-and-Authentication

# Users and Authentication
Relevant source files
- [users/__init__.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/__init__.py)
- [users/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/admin.py)
- [users/apps.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/apps.py)
- [users/forms.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/forms.py)
- [users/managers.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py)
- [users/migrations/0001_initial.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/migrations/0001_initial.py)
- [users/migrations/__init__.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/migrations/__init__.py)
- [users/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/models.py)
- [users/templates/accounts/login.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/templates/accounts/login.html)
- [users/templates/accounts/signup.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/templates/accounts/signup.html)
- [users/tests.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/tests.py)
- [users/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/urls.py)
- [users/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/views.py)

## Purpose and Scope

This page covers the implementation of the custom email-based authentication system in LeetLog. It details the custom `User` model, the `UserManager` class responsible for user and superuser creation, authentication views (`signup_view`, `login_view`, `logout_view`), form validation logic (`SignupForm`, `LoginForm`), Django admin configuration, and account templates.

---

## 1. Custom User Model and Manager Architecture

LeetLog replaces Django's default username-centric authentication model with an email-first architecture. The custom `User` model inherits from `AbstractUser`[users/models.py1-7](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/models.py#L1-L7) and redefines the primary login credential to use the `email` field instead of a username [users/models.py11](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/models.py#L11-L11)

The `username` field is retained as an optional, nullable, and unique database column (`blank=True, null=True, unique=True`) [users/models.py8](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/models.py#L8-L8) to satisfy database constraints and superuser requirements, while normal users register solely with their email, first name, last name, and password [users/managers.py7-11](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L7-L11)

### Diagram: User Model and Manager Code Entities

[Flowchart Diagram]

Sources: [users/models.py1-27](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/models.py#L1-L27)[users/managers.py1-59](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L1-L59)

### Manager Implementation Details

The `UserManager` extends `BaseUserManager`[users/managers.py4](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L4-L4) and provides custom logic for two distinct creation pathways:

1. **`create_user()`**: Enforces the presence of `email`, `first_name`, and `last_name`[users/managers.py12-17](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L12-L17) It normalizes the email address [users/managers.py19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L19-L19) explicitly defaults `is_staff` and `is_superuser` to `False`[users/managers.py20-21](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L20-L21) hashes the password using `user.set_password(password)`[users/managers.py29](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L29-L29) and saves the record to the database [users/managers.py30](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L30-L30)
2. **`create_superuser()`**: Designed for Django management commands like `createsuperuser`. It requires both `email` and `username`[users/managers.py37-40](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L37-L40) assigns `is_staff=True`, `is_superuser=True`, and `is_active=True`[users/managers.py43-45](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L43-L45) and persists the superuser instance [users/managers.py52-58](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L52-L58)

Model helper methods `get_full_name()` and `get_short_name()` handle string formatting for user name resolution, falling back to the email address if names are missing [users/models.py22-27](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/models.py#L22-L27)

Sources: [users/models.py1-27](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/models.py#L1-L27)[users/managers.py1-59](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/managers.py#L1-L59)

---

## 2. Authentication Views and Request Flow

Authentication endpoints are implemented as Function-Based Views (FBVs) in `users/views.py`. These views handle user registration, session establishment, and termination while preventing redundant authenticated requests by redirecting active sessions to the dashboard [users/views.py12-52](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/views.py#L12-L52)

### Diagram: Authentication Request Lifecycle

```mermaid
sequenceDiagram
    participant Browser as "Client Browser"
    participant View as "users/views.py"
    participant Form as "users/forms.py"
    participant Model as "users/models.py"
    participant DB as "PostgreSQL DB"
    Note over Browser,DB: Signup Flow
    Browser->>View: GET /users/signup/
    View->>Browser: Renders accounts/signup.html with SignupForm
    Browser->>View: POST /users/signup/ (FormData)
    View->>Form: SignupForm(request.POST)
    Form->>Form: is_valid() & clean_email()
    Form-->>View: cleaned_data
    View->>Model: User.objects.create_user(...)
    Model->>DB: INSERT INTO users_user
    View->>Browser: login(request, user) & redirect dashboard
    Note over Browser,DB: Login Flow
    Browser->>View: POST /users/login/
    View->>Form: LoginForm(request.POST)
    Form->>Form: authenticate(email=email, password=password)
    Form-->>View: self.user found
    View->>Browser: login(request, form.user) & redirect dashboard
```

Sources: [users/views.py12-46](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/views.py#L12-L46)[users/forms.py10-84](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/forms.py#L10-L84)

### View Breakdown

- **`signup_view()`**: Checks if `request.user.is_authenticated` is true; if so, redirects to `dashboard:dashboard`[users/views.py12-14](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/views.py#L12-L14) On a `POST` request, it validates `SignupForm`, instantiates a user via `User.objects.create_user()`, calls Django's `login()` utility, and redirects to the dashboard [users/views.py16-26](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/views.py#L16-L26) On `GET`, it supplies an unbound `SignupForm` to `accounts/signup.html`[users/views.py27-30](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/views.py#L27-L30)
- **`login_view()`**: Rejects authenticated users [users/views.py33-35](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/views.py#L33-L35) Validates `LoginForm` on `POST` requests, logs the authenticated user in via `login(request, form.user)`, and redirects [users/views.py38-42](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/views.py#L38-L42) Renders `accounts/login.html` on `GET`[users/views.py43-46](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/views.py#L43-L46)
- **`logout_view()`**: Restricts logouts to `POST` requests for security, calls `logout(request)`, and redirects to `users:login`[users/views.py49-52](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/views.py#L49-L52)

Sources: [users/views.py12-52](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/views.py#L12-L52)

---

## 3. Forms and Validation Logic

Forms in `users/forms.py` handle user input parsing, custom validation constraints, and styling attribute injection for Tailwind integration.

### `SignupForm`

`SignupForm` collects `first_name`, `last_name`, `email`, `password`, and `password_confirm`[users/forms.py10-44](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/forms.py#L10-L44)

- **`clean_email()`**: Queries the database to verify whether an account with the supplied email already exists, raising a `ValidationError` if a duplicate is found [users/forms.py46-50](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/forms.py#L46-L50)
- **`clean()`**: Compares `password` and `password_confirm`, attaching a validation error to `password_confirm` if they do not match [users/forms.py52-58](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/forms.py#L52-L58)

### `LoginForm`

`LoginForm` collects `email` and `password`[users/forms.py61-74](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/forms.py#L61-L74)

- **`clean()`**: Uses Django's built-in `authenticate` backend with the `email` keyword argument (`authenticate(email=email, password=password)`) [users/forms.py81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/forms.py#L81-L81) If authentication fails (returning `None`), it raises a non-field `ValidationError` for invalid credentials [users/forms.py82-83](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/forms.py#L82-L83)

Sources: [users/forms.py1-84](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/forms.py#L1-L84)

---

## 4. Django Admin Integration

The custom `User` model is registered in the Django admin site via `UserAdmin` subclassing `BaseUserAdmin`[users/admin.py2-7](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/admin.py#L2-L7)

### Configuration Highlights

- **Ordering & Display**: Default ordering is set to `email`[users/admin.py8](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/admin.py#L8-L8) and list views display `email`, `username`, `first_name`, `last_name`, `is_staff`, and `is_active`[users/admin.py9](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/admin.py#L9-L9)
- **Search Fields**: Enables searching across `email`, `username`, `first_name`, and `last_name`[users/admin.py10](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/admin.py#L10-L10)
- **Fieldsets**: Organizes model fields into logical administrative groups: core credentials (`email`, `username`, `password`), personal info (`first_name`, `last_name`), permissions (`is_active`, `is_staff`, `is_superuser`, `groups`, `user_permissions`), and audit timestamps (`last_login`, `date_joined`) [users/admin.py12-17](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/admin.py#L12-L17)
- **Add Fieldsets**: Configures the creation form in the admin interface to prompt for `email`, `username`, `first_name`, `last_name`, and password confirmation fields (`password1`, `password2`) [users/admin.py19-24](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/admin.py#L19-L24)

Sources: [users/admin.py1-27](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/admin.py#L1-L27)

---

## 5. Account Templates and UI Layout

Account management templates reside in `users/templates/accounts/` and extend the global `base.html` template layout [users/templates/accounts/login.html1](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/templates/accounts/login.html#L1-L1)[users/templates/accounts/signup.html1](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/templates/accounts/signup.html#L1-L1)

- **`login.html`**: Renders an authentication card containing a form with CSRF protection, non-field error banners, floating form groups for email and password input, and a submit button [users/templates/accounts/login.html10-51](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/templates/accounts/login.html#L10-L51) Loads dedicated styling via `{% static 'css/login.css' %}`[users/templates/accounts/login.html7](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/templates/accounts/login.html#L7-L7)
- **`signup.html`**: Renders a registration card with a dual-column row for first and second names, followed by email and double-password confirmation fields [users/templates/accounts/signup.html11-76](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/templates/accounts/signup.html#L11-L76) Loads dedicated styling via `{% static 'css/signup.css' %}`[users/templates/accounts/signup.html7](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/templates/accounts/signup.html#L7-L7)

Sources: [users/templates/accounts/login.html1-51](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/templates/accounts/login.html#L1-L51)[users/templates/accounts/signup.html1-76](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/users/templates/accounts/signup.html#L1-L76)

---

# 2.2-Tags-and-Folders

# Tags and Folders
Relevant source files
- [tags/__init__.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/__init__.py)
- [tags/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/admin.py)
- [tags/apps.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/apps.py)
- [tags/forms.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/forms.py)
- [tags/migrations/0001_initial.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/migrations/0001_initial.py)
- [tags/migrations/__init__.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/migrations/__init__.py)
- [tags/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py)
- [tags/templates/tags/detail.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/templates/tags/detail.html)
- [tags/templates/tags/folder_edit.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/templates/tags/folder_edit.html)
- [tags/templates/tags/list.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/templates/tags/list.html)
- [tags/templates/tags/tag_edit.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/templates/tags/tag_edit.html)
- [tags/tests.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/tests.py)
- [tags/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py)

## Purpose and Scope

The `tags` app provides a hierarchical classification and organization system across LeetLog. It introduces two core domain models—`TagFolder` and `Tag`—which enable users to group related concepts, companies, topics, or difficulty descriptors into structured folders and customize them with visual color presets. Furthermore, every domain model in LeetLog maintains a Many-to-Many relationship with `Tag`, enabling centralized aggregation and cross-module filtering.

Sources: `[tags/apps.py:1-6]`, [tags/models.py1-65](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py#L1-L65)

---

## Core Data Models: `TagFolder` and `Tag`

The tagging architecture relies on a two-tier hierarchy: a `TagFolder` owned by a specific user, containing multiple `Tag` entities.

### `TagFolder` Model

`TagFolder` represents a collection category (e.g., "Data Structures", "Companies", "Topics").

- **Primary Key**: `id` configured as a UUID (`uuid.uuid4`, non-editable) [tags/models.py8-12](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py#L8-L12).
- **User Ownership**: `user` ForeignKey pointing to `settings.AUTH_USER_MODEL` with `on_delete=models.CASCADE` and `related_name="tag_folders"`[tags/models.py13-17](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py#L13-L17).
- **Attributes**: `name` (CharField, max length 100) and `created_at` (DateTimeField auto-added) [tags/models.py18-19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py#L18-L19).
- **Constraints**: `unique_together = ["user", "name"]` ensures folder names are unique per user [tags/models.py21-23](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py#L21-L23).

### `Tag` Model

`Tag` represents an individual label belonging to a specific folder.

- **Primary Key**: UUID `id`[tags/models.py41-45](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py#L41-L45).
- **User Ownership**: `user` ForeignKey (`related_name="tags"`) [tags/models.py46-50](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py#L46-L50).
- **Folder Link**: `folder` ForeignKey pointing to `TagFolder` (`related_name="tags"`, cascade delete) [tags/models.py51-55](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py#L51-L55).
- **Attributes**: `name` (CharField max length 100), `color` (CharField max length 7, defaulting to `#EAB308`) [tags/models.py56-58](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py#L56-L58).
- **Color Presets**: A predefined list of 8 hex color strings (`#EAB308`, `#60A5FA`, `#4ADE80`, `#F87171`, `#A78BFA`, `#F472B6`, `#34D399`, `#FB923C`) available for UI selection [tags/models.py30-39](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py#L30-L39).
- **Constraints**: `unique_together = ["user", "folder", "name"]` prevents duplicate tag names within the same folder for a given user [tags/models.py60-62](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/models.py#L60-L62).

*Figure 1: Class and relationship structure bridging database models in `tags/models.py` to user ownership.*

Sources: `[tags/models.py:1-66]`, [tags/migrations/0001_initial.py1-46](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/migrations/0001_initial.py#L1-L46)

---

## Forms and Request Validation

Model forms handle user input validation and dynamic query scoping.

### `TagFolderForm`

A simple `ModelForm` wrapping `TagFolder` with a single `name` field using a styled Tailwind `form-input` widget [tags/forms.py6-15](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/forms.py#L6-L15).

### `TagForm`

A `ModelForm` wrapping `Tag` with fields `["folder", "name", "color"]`[tags/forms.py18-39](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/forms.py#L18-L39).

- **Dynamic User Scoping**: The `__init__` method accepts a `user` keyword argument and restricts the `folder` field queryset to folders owned exclusively by that user (`TagFolder.objects.filter(user=user)`) [tags/forms.py19-22](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/forms.py#L19-L22).
- **Widgets**: Uses a native color picker input (`type="color"`) for the `color` field and styled text/select inputs [tags/forms.py27-39](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/forms.py#L27-L39).

Sources: [tags/forms.py1-39](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/forms.py#L1-L39)

---

## CRUD Views and Request Lifecycle

All views in `tags/views.py` are protected by the `@login_required` decorator and enforce user-level data isolation.

| View Name | HTTP Methods | Description |
| --- | --- | --- |
| `list_view` | GET | Fetches all `TagFolder` instances for `request.user` with pre-fetched `.tags`, along with unbound `TagFolderForm` and `TagForm` instances. Renders `tags/list.html`[tags/views.py17-27](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py#L17-L27). |
| `folder_create` | POST | Validates `TagFolderForm`, assigns `request.user`, saves folder, adds success message, and redirects to `tags:list`[tags/views.py30-40](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py#L30-L40). |
| `folder_edit` | GET, POST | Retrieves folder by PK and user, handles edits via `TagFolderForm`, renders `tags/folder_edit.html`[tags/views.py43-58](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py#L43-L58). |
| `folder_delete` | POST | Deletes specified folder and cascades deletion to its child tags [tags/views.py61-70](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py#L61-L70). |
| `tag_create` | POST | Validates `TagForm` with `user=request.user`, saves tag, and redirects [tags/views.py72-83](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py#L72-L83). |
| `tag_edit` | GET, POST | Updates existing tag properties via `TagForm`, renders `tags/tag_edit.html`[tags/views.py85-100](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py#L85-L100). |
| `tag_delete` | POST | Deletes specified tag [tags/views.py103-112](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py#L103-L112). |
| `tag_detail` | GET | Aggregates up to 20 recent records from all six tracking modules associated with the tag and renders `tags/detail.html`[tags/views.py114-156](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py#L114-L156). |

Sources: [tags/views.py1-156](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py#L1-L156)

---

## Multi-Module Domain Attachment (`tag_detail`)

Because every core tracking domain model in LeetLog includes a Many-to-Many field pointing to `Tag`, the `tag_detail` view performs cross-app queries to aggregate related entities [tags/views.py114-156](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py#L114-L156).

*Figure 2: Data flow and view execution for `tag_detail` in `tags/views.py` querying all six domain modules.*

Sources: [tags/views.py114-156](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/views.py#L114-L156), [tags/templates/tags/detail.html1-156](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/templates/tags/detail.html#L1-L156)

---

## Admin Configuration

The Django admin interface registers both models with inline editing support [tags/admin.py1-24](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/admin.py#L1-L24):

- `TagInline`: Tabular inline for `Tag` models within `TagFolderAdmin`, exposing fields `["name", "color"]`[tags/admin.py6-10](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/admin.py#L6-L10).
- `TagFolderAdmin`: Displays folder name, user, and creation date with user list filtering and search capabilities [tags/admin.py12-18](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/admin.py#L12-L18).
- `TagAdmin`: Displays tag name, parent folder, user, and color preset with folder and user filters [tags/admin.py20-24](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/admin.py#L20-L24).

Sources: [tags/admin.py1-24](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/tags/admin.py#L1-L24)

---

# 2.3-Database-Models-and-Migrations

# Database Models and Migrations
Relevant source files
- [coding_questions/forms.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/forms.py)
- [coding_questions/migrations/0002_codingquestion_tags.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/migrations/0002_codingquestion_tags.py)
- [coding_questions/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py)
- [dsa/migrations/0002_dsaconcept_tags.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/migrations/0002_dsaconcept_tags.py)
- [interview_questions/migrations/0002_interviewquestion_tags.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/migrations/0002_interviewquestion_tags.py)
- [jobs/__init__.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/__init__.py)
- [jobs/apps.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/apps.py)
- [jobs/migrations/0002_jobapplication_tags.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/migrations/0002_jobapplication_tags.py)
- [jobs/migrations/__init__.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/migrations/__init__.py)
- [jobs/tests.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/tests.py)
- [leetcode/migrations/0002_leetcodeproblem_tags.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/migrations/0002_leetcodeproblem_tags.py)
- [system_design/migrations/0001_initial.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/migrations/0001_initial.py)
- [system_design/migrations/0002_systemdesign_tags.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/migrations/0002_systemdesign_tags.py)

## Purpose and Scope

This document catalogs the data persistence layer of LeetLog, documenting all Django models, architectural patterns (such as UUID primary keys and user-scoped foreign keys), and the migration history. Special attention is given to the cross-cutting tag integration implemented via the `0002` migrations across all feature apps, linking domain models to the central `tags` application.

Sources: `coding_questions/models.py:1-30`, `coding_questions/migrations/0002_codingquestion_tags.py:1-19`

---

## Universal Model Architecture Patterns

LeetLog domain models share consistent architectural choices to ensure multi-tenant isolation, unique identifiers, and modular extensibility:

1. **UUID Primary Keys**: All core models use non-sequential UUID4 primary keys (`models.UUIDField`) to prevent enumeration attacks and facilitate distributed record creation.
2. **User-Scoped Foreign Keys**: Every resource model maintains a foreign key pointing to `settings.AUTH_USER_MODEL` with `on_delete=models.CASCADE`, guaranteeing strict per-user data isolation.
3. **Universal Tagging Relationship**: Through the `0002` migration cycle, all domain models incorporate a `ManyToManyField` targeting `tags.Tag` with `blank=True`.

Sources: `coding_questions/models.py:7-23`, `coding_questions/migrations/0002_codingquestion_tags.py:1-19`

---

## Comprehensive Model Catalog

The persistence layer spans multiple Django applications, each housing specialized tracking domains. The table below outlines the core models, their underlying database definitions, and their file locations.

| App Name | Model Name | Primary Key Type | Key Fields | Tag Relation | Source File |
| --- | --- | --- | --- | --- | --- |
| `coding_questions` | `CodingQuestion` | UUID4 (`UUIDField`) | `question`, `repository_link`, `notes`, `date_created` | `tags.Tag` (M2M) | [coding_questions/models.py7-23](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py#L7-L23) |
| `dsa` | `DSAConcept` | UUID4 (`UUIDField`) | `concept`, `mastery_level`, `resources`, `notes` | `tags.Tag` (M2M) | [dsa/migrations/0002_dsaconcept_tags.py1-19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/migrations/0002_dsaconcept_tags.py#L1-L19) |
| `interview_questions` | `InterviewQuestion` | UUID4 (`UUIDField`) | `question`, `answer`, `company` | `tags.Tag` (M2M) | [interview_questions/migrations/0002_interviewquestion_tags.py1-19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/migrations/0002_interviewquestion_tags.py#L1-L19) |
| `jobs` | `JobApplication` | UUID4 (`UUIDField`) | `company`, `role`, `status`, `salary`, `applied_date` | `tags.Tag` (M2M) | [jobs/migrations/0002_jobapplication_tags.py1-19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/jobs/migrations/0002_jobapplication_tags.py#L1-L19) |
| `leetcode` | `LeetCodeProblem` | UUID4 (`UUIDField`) | `title`, `difficulty`, `status`, `ease_factor`, `interval` | `tags.Tag` (M2M) | [leetcode/migrations/0002_leetcodeproblem_tags.py1-19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/migrations/0002_leetcodeproblem_tags.py#L1-L19) |
| `system_design` | `SystemDesign` | UUID4 (`UUIDField`) | `title`, `architecture_overview`, `components` | `tags.Tag` (M2M) | [system_design/migrations/0002_systemdesign_tags.py1-19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/migrations/0002_systemdesign_tags.py#L1-L19) |

Sources: `coding_questions/models.py:1-30`, `coding_questions/migrations/0002_codingquestion_tags.py:1-19`, `dsa/migrations/0002_dsaconcept_tags.py:1-20`, `interview_questions/migrations/0002_interviewquestion_tags.py:1-20`, `jobs/migrations/0002_jobapplication_tags.py:1-20`, `leetcode/migrations/0002_leetcodeproblem_tags.py:1-20`, `system_design/migrations/0002_systemdesign_tags.py:1-20`

---

## Migration History and the `0002` Tag Integration Pattern

Every domain app follows a two-stage initial migration sequence:

1. **`0001_initial`**: Establishes the foundational table structure, scalar fields, user foreign keys, and internal constraints without tag dependencies.
2. **`0002_*_tags`**: Introduces a database-level `ManyToManyField` operation (`migrations.AddField`) linking the domain model to `tags.Tag`.

As illustrated in the migration graph above, all `0002` migrations declare an explicit dependency on `('tags', '0001_initial')` to ensure proper relational integrity during database migration execution.

For example, the coding questions app implements this migration structure:

Sources: `coding_questions/migrations/0002_codingquestion_tags.py:6-19`, `dsa/migrations/0002_dsaconcept_tags.py:6-19`, `interview_questions/migrations/0002_interviewquestion_tags.py:6-19`, `jobs/migrations/0002_jobapplication_tags.py:6-19`, `leetcode/migrations/0002_leetcodeproblem_tags.py:6-19`, `system_design/migrations/0002_systemdesign_tags.py:6-19`

---

# 3-Practice-Tracking-Modules

# Practice Tracking Modules
Relevant source files
- [dsa/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/admin.py)
- [dsa/migrations/0001_initial.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/migrations/0001_initial.py)
- [dsa/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py)
- [dsa/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/urls.py)
- [dsa/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/views.py)
- [leetcode/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/admin.py)
- [leetcode/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/models.py)
- [leetcode/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/views.py)

## Purpose and Scope

The Practice Tracking module suite provides domain-specific data models, CRUD workflows, and algorithmic scheduling designed to track technical interview preparation. This parent page outlines the architecture governing the LeetCode problem tracker and the Data Structures and Algorithms (DSA) concept tracker. Both apps enforce user-scoped data isolation via foreign keys to `settings.AUTH_USER_MODEL` [leetcode/models.py:25-29, dsa/models.py:20-24], utilize UUID primary keys [leetcode/models.py:20-24, dsa/models.py:15-19], and integrate with the global tagging system via ManyToMany relationships [leetcode/models.py:46, dsa/models.py:34].

For deep technical specifications, implementation details, form classes, and UI template structures, see the child pages:

- [LeetCode Tracker](/Nashiol/LeetLog/3.1-leetcode-tracker)
- [DSA Concepts](/Nashiol/LeetLog/3.2-dsa-concepts)

Sources:

- [leetcode/models.py20-46](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/models.py#L20-L46)
- [dsa/models.py15-34](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L15-L34)

---

## Architecture of Practice Modules

The practice tracking domain is split into two primary Django apps: `leetcode` and `dsa`. The `leetcode` app emphasizes iterative problem-solving augmented by an automated spaced repetition engine, whereas the `dsa` app focuses on conceptual mastery, resource cataloging, and rich-text note taking.

*Diagram 1: Practice Tracking Architecture and Code Entity Mapping*

Sources:

- [leetcode/views.py15-35](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/views.py#L15-L35)
- [leetcode/models.py7-53](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/models.py#L7-L53)
- [dsa/views.py13-25](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/views.py#L13-L25)
- [dsa/models.py7-41](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L7-L41)

---

## LeetCode Problem Tracker Overview

The LeetCode module manages algorithmic problem attempts, difficulty classifications (`easy`, `medium`, `hard`), programming languages used, solution links, and review schedules. All records are bound to the authenticated user via `user` field lookups in view functions like `leetcode_list_view()` and `leetcode_detail_view()` [leetcode/views.py:14-69].

Core tracking attributes include `repetition_count`, `ease_factor`, and `next_review_date`, which are dynamically mutated by the underlying SuperMemo (SM-2) scheduling module upon user review submission [leetcode/models.py:38-40, leetcode/views.py:110-134]. The app exposes administrative management via `LeetCodeProblemAdmin` [leetcode/admin.py:6-21].

For full implementation details, model field definitions, CRUD views, forms, and templates, see [LeetCode Tracker](/Nashiol/LeetLog/3.1-leetcode-tracker).

Sources:

- [leetcode/models.py7-53](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/models.py#L7-L53)
- [leetcode/views.py14-133](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/views.py#L14-L133)
- [leetcode/admin.py6-20](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/admin.py#L6-L20)

---

## DSA Concepts Tracker Overview

The DSA Concepts module tracks conceptual understanding of foundational computer science topics. Unlike the algorithmic problem tracker, `DSAConcept` records emphasize theoretical study materials, primary resources utilized (`resource_used`), and structured progression through distinct mastery levels (`not_started`, `learning`, `comfortable`, `mastered`) [dsa/models.py:7-32].

Views such as `dsa_list_view()` and `dsa_detail_view()` enforce login security through `@login_required` decorators and filter records by the active user context [dsa/views.py:12-52]. The URL dispatcher maps these views under the `dsa` namespace [dsa/urls.py:5-13], and administrative oversight is registered in `DSAConceptAdmin` [dsa/admin.py:6-18].

For full code structure, form processing, and template rendering details, see [DSA Concepts](/Nashiol/LeetLog/3.2-dsa-concepts).

Sources:

- [dsa/models.py7-41](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L7-L41)
- [dsa/views.py12-90](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/views.py#L12-L90)
- [dsa/urls.py5-13](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/urls.py#L5-L13)
- [dsa/admin.py6-17](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/admin.py#L6-L17)

---

# 3.1-LeetCode-Tracker

# LeetCode Tracker
Relevant source files
- [leetcode/__init__.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/__init__.py)
- [leetcode/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/admin.py)
- [leetcode/apps.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/apps.py)
- [leetcode/forms.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/forms.py)
- [leetcode/migrations/__init__.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/migrations/__init__.py)
- [leetcode/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/models.py)
- [leetcode/templates/leetcode/detail.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/templates/leetcode/detail.html)
- [leetcode/templates/leetcode/edit.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/templates/leetcode/edit.html)
- [leetcode/templates/leetcode/list.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/templates/leetcode/list.html)
- [leetcode/templates/leetcode/new.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/templates/leetcode/new.html)
- [leetcode/tests.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/tests.py)
- [leetcode/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/views.py)
- [static/css/leetcode.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/leetcode.css)

## Purpose and Scope

The LeetCode Tracker module is responsible for managing solved algorithmic problems, tracking review schedules via spaced repetition, and maintaining code solutions and personal study notes. It provides complete CRUD operations, user-scoped querysets, filtering by difficulty, search functionality, and rich-text editing via Quill.js.

For detailed information on the underlying spaced repetition algorithm, rating states, and mastery transitions, see [SM-2 Spaced Repetition Engine](/Nashiol/LeetLog/3.1.1-sm-2-spaced-repetition-engine).

Sources: `leetcode/models.py:7-54`, `leetcode/views.py:14-134`

---

## Model Architecture

The core data structure is the `LeetCodeProblem` model, defined in `leetcode/models.py`. It stores problem metadata, difficulty ratings, language choices, study notes, and the parameters required by the SM-2 algorithm (`repetition_count`, `ease_factor`, `next_review_date`, and `status`).

*Figure 1: LeetCodeProblem model relationships and schema.*

Sources: `leetcode/models.py:7-54`

---

## CRUD Views and Routing

All LeetCode tracker views require authentication via the `@login_required` decorator and restrict querysets to the requesting user (`request.user`). The module defines views for listing, creating, viewing details, editing, deleting, and submitting reviews.

- `leetcode_list_view`: Filters problems by user, optional difficulty parameter (`easy`, `medium`, `hard`), and search queries (`q`) matching question text or problem numbers (`leetcode/views.py:15-35`).
- `leetcode_create_view`: Handles new problem submission, defaulting `next_review_date` to today and status to `in_progress` (`leetcode/views.py:39-54`).
- `leetcode_detail_view`: Fetches a single user-owned problem and instantiates a `ReviewForm` for review submissions (`leetcode/views.py:58-69`).
- `leetcode_edit_view` & `leetcode_delete_view`: Manages updates and deletion for existing records (`leetcode/views.py:73-107`).
- `leetcode_review_view`: Processes SM-2 review ratings and recalculates intervals (`leetcode/views.py:111-134`).

Sources: `leetcode/views.py:1-134`

---

## Forms and Validation

Form handling is partitioned into model-backed problem creation/editing and transient review submissions.

- `LeetCodeProblemForm`: Inherits from `forms.ModelForm`. In its `__init__` method, it dynamically filters the available `tags` queryset to only include tags owned by the current user (`leetcode/forms.py:8-63`). It maps text areas to hidden inputs for Quill rich-text integration (`leetcode/forms.py:55-57`).
- `ReviewForm`: A standard `forms.Form` containing a hidden `rating` choice field with values `hard`, `medium`, `easy`, and `very_easy` (`leetcode/forms.py:65-77`).

*Figure 2: Problem creation flow and form validation lifecycle.*

Sources: `leetcode/forms.py:1-77`, `leetcode/views.py:39-54`

---

## Templates and UI Integration

The LeetCode module utilizes custom Tailwind styling and the `leetcode.css` design system (`static/css/leetcode.css:1-80`).

- `leetcode/templates/leetcode/list.html`: Provides a tabular view of all logged problems, difficulty filter dropdowns, search counters, and dynamic status badges (`leetcode/templates/leetcode/list.html:11-108`).
- `leetcode/templates/leetcode/detail.html`: Renders full problem parameters, action buttons (Review, Edit, Delete), external links, and Quill-rendered markdown/HTML notes (`leetcode/templates/leetcode/detail.html:11-102`).
- `leetcode/templates/leetcode/new.html` & `leetcode/templates/leetcode/edit.html`: Share a form layout integrating Quill.js version 1.3.7 via CDN (`leetcode/templates/leetcode/new.html:8-141`, `leetcode/templates/edit.html:8-145`).

Sources: `static/css/leetcode.css:1-80`, `leetcode/templates/leetcode/list.html:1-108`, `leetcode/templates/leetcode/detail.html:1-102`, `leetcode/templates/leetcode/new.html:1-141`, `leetcode/templates/leetcode/edit.html:1-145`

---

## Admin Registration

The `LeetCodeProblem` model is registered with the Django admin interface via `LeetCodeProblemAdmin`, providing list display columns for problem numbers, titles, difficulties, languages, statuses, dates, and owners, alongside search and filter configurations (`leetcode/admin.py:6-21`).

Sources: `leetcode/admin.py:6-21`

---

# 3.1.1-SM-2-Spaced-Repetition-Engine

# SM-2 Spaced Repetition Engine
Relevant source files
- [leetcode/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/admin.py)
- [leetcode/migrations/0001_initial.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/migrations/0001_initial.py)
- [leetcode/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/models.py)
- [leetcode/sm2.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/sm2.py)
- [leetcode/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/urls.py)
- [leetcode/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/views.py)

## Purpose and Scope

This document specifies the technical implementation of the SM-2 Spaced Repetition Engine located in `leetcode/sm2.py`, its supporting data types and mappings, status and mastery transitions, and how view handlers in `leetcode/views.py` apply the resulting review outcomes to `LeetCodeProblem` model instances in `leetcode/models.py`.

---

## Types, Mappings, and Data Structures

The engine defines strict typing and configuration mappings using Python's `dataclasses`, `typing.Literal`, and dictionaries.

The rating input is constrained by the `Rating` type literal, accepting `"hard"`, `"medium"`, `"easy"`, or `"very_easy"`. The problem status is governed by the `Status` type literal, supporting `"in_progress"`, `"due_for_review"`, and `"mastered"`.

The calculation output is encapsulated in the `ReviewResult` dataclass, which holds the computed `next_review_date`, `new_ease_factor`, `new_repetition_count`, and `new_status`.

```
+-----------------------------------------------------------------------------------+
|                              Code Entity: sm2.py                                  |
|                                                                                   |
|  Rating = Literal["hard", "medium", "easy", "very_easy"]                          |
|  Status = Literal["in_progress", "due_for_review", "mastered"]                    |
|                                                                                   |
|  ReviewResult (dataclass)                                                         |
|    - next_review_date: date                                                       |
|    - new_ease_factor: float                                                       |
|    - new_repetition_count: int                                                    |
|    - new_status: Status                                                           |
+-----------------------------------------------------------------------------------+

```

*Figure 1: Code entity layout for SM-2 types and dataclasses.*

### Rating Maps and Intervals

The engine maps each `Rating` to an interval shift in days (`INTERVAL_MAP`) and an ease factor adjustment (`EASE_MAP`). A global floor constraint `MIN_EASE_FACTOR` is enforced at `1.3`.

| Rating | Interval (Days) | Ease Factor Adjustment |
| --- | --- | --- |
| `"hard"` | 1 | `-0.2` |
| `"medium"` | 3 | `0.0` |
| `"easy"` | 7 | `+0.1` |
| `"very_easy"` | 14 | `+0.15` |

Sources: [leetcode/sm2.py1-32](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/sm2.py#L1-L32)

---

## Algorithm Implementation (`calculate_next_review`)

The core function `calculate_next_review()` computes updated spaced repetition parameters based on existing problem metrics and user feedback.

```
+-----------------------------------------------------------------------------------+
|                        calculate_next_review() Execution                          |
|                                                                                   |
|  Inputs: current_ease_factor, repetition_count, rating                            |
|                                                                                   |
|  1. new_ease_factor = max(current_ease_factor + EASE_MAP[rating], 1.3)           |
|  2. new_repetition_count = repetition_count + 1                                   |
|  3. interval_days = INTERVAL_MAP[rating]                                          |
|  4. next_review_date = date.today() + timedelta(days=interval_days)               |
|  5. Evaluate Status Transitions (see Mastery Rules)                               |
|  6. Return ReviewResult(...)                                                      |
+-----------------------------------------------------------------------------------+

```

*Figure 2: Data transformation flow inside `calculate_next_review`.*

Sources: [leetcode/sm2.py34-59](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/sm2.py#L34-L59)

---

## Mastery Transitions and Status Rules

After computing the new repetition count, ease factor, and review interval, `calculate_next_review()` applies deterministic conditional checks to determine the `new_status`:

1. **Mastered**: If `new_repetition_count >= 4` and the `rating` is either `"easy"` or `"very_easy"`, `new_status` is set to `"mastered"`.
2. **Due for Review**: If the user rates the problem as `"hard"`, `new_status` is forced to `"due_for_review"`, regardless of repetition count.
3. **In Progress**: For all other combinations, `new_status` defaults to `"in_progress"`.

*Figure 3: Status transition logic tree.*

Sources: [leetcode/sm2.py47-52](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/sm2.py#L47-L52)

---

## View Integration and Application of `ReviewResult`

When a user submits a review via the review form on a problem detail page, `leetcode_review_view` handles the POST request, invokes `calculate_next_review()`, and updates the persistent `LeetCodeProblem` record.

*Figure 4: Sequence diagram for review submission and model state update.*

### Persistence Mapping in `leetcode/views.py`

The view unpacks the attributes returned by `ReviewResult` directly onto the fetched `LeetCodeProblem` instance before issuing an SQL persistence write:

- `problem.next_review_date` receives `result.next_review_date`[leetcode/views.py126](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/views.py#L126-L126).
- `problem.ease_factor` receives `result.new_ease_factor`[leetcode/views.py127](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/views.py#L127-L127).
- `problem.repetition_count` receives `result.new_repetition_count`[leetcode/views.py128](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/views.py#L128-L128).
- `problem.status` receives `result.new_status`[leetcode/views.py129](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/views.py#L129-L129).

Sources: `[leetcode/views.py:111-134]`, [leetcode/models.py38-45](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/leetcode/models.py#L38-L45)

---

# 3.2-DSA-Concepts

# DSA Concepts
Relevant source files
- [dsa/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/admin.py)
- [dsa/apps.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/apps.py)
- [dsa/forms.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/forms.py)
- [dsa/migrations/0001_initial.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/migrations/0001_initial.py)
- [dsa/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py)
- [dsa/templates/dsa/detail.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/detail.html)
- [dsa/templates/dsa/edit.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/edit.html)
- [dsa/templates/dsa/list.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/list.html)
- [dsa/templates/dsa/new.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/new.html)
- [dsa/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/urls.py)
- [dsa/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/views.py)
- [static/css/dsa.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/dsa.css)
- [static/css/notes.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/notes.css)

The Data Structures and Algorithms (DSA) Concepts module provides a structured environment for tracking study sessions, resource usage, mastery progression, and rich-text notes for specific computer science topics. It integrates with the global user-scoped tag system and leverages a dedicated styling and rich-text rendering pipeline.

Sources: `dsa/models.py:1-42`[dsa/models.py1-41](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L1-L41)`dsa/apps.py:1-5`[dsa/apps.py1-5](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/apps.py#L1-L5)

---

## 1. Database Model and Mastery Taxonomy

The core domain entity is the `DSAConcept` model, which records individual study topics, associated resources, date of study, and a multi-level mastery classification.

### `DSAConcept` Model Structure

Every concept instance is tied to a specific user via a foreign key relationship and utilizes a UUID primary key.

- **Primary Key:**`id` (`models.UUIDField`) [dsa/models.py15-19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L15-L19)
- **User Ownership:**`user` (`models.ForeignKey` to `AUTH_USER_MODEL`) [dsa/models.py20-24](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L20-L24)
- **Topic & Resource:**`topic` (`CharField`) [dsa/models.py25](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L25-L25) and `resource_used` (`CharField`) [dsa/models.py26](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L26-L26)
- **Rich-Text Notes:**`notes` (`TextField`, blank) [dsa/models.py27](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L27-L27)
- **Mastery Level:**`mastery_level` (`CharField` with choices) [dsa/models.py28-32](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L28-L32)
- **Study Date:**`date_studied` (`DateField`) [dsa/models.py33](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L33-L33)
- **Tagging:**`tags` (`models.ManyToManyField` targeting `tags.Tag`) [dsa/models.py34](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L34-L34)

### Mastery Level Choices

The `MASTERY_CHOICES` enumeration defines four progression states:

1. `not_started`: "Not Started" (Default) [dsa/models.py9](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L9-L9)
2. `learning`: "Learning" [dsa/models.py10](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L10-L10)
3. `comfortable`: "Comfortable" [dsa/models.py11](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L11-L11)
4. `mastered`: "Mastered" [dsa/models.py12](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L12-L12)

[Flowchart Diagram]

*Sources: `dsa/models.py:1-42`[dsa/models.py1-41](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/models.py#L1-L41)`dsa/admin.py:1-18`[dsa/admin.py1-17](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/admin.py#L1-L17)`static/css/dsa.css:56-84`[static/css/dsa.css56-83](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/dsa.css#L56-L83)*

---

## 2. Forms and Quill Rich-Text Integration

The form layer manages user input validation and couples Django `ModelForm` definitions with a client-side Quill rich-text editor instance.

### `DSAConceptForm` Implementation

The `DSAConceptForm` class filters the available tag queryset during initialization to restrict options to those created by the authenticated user [dsa/forms.py6-12](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/forms.py#L6-L12)

- **Field mapping:** Includes `topic`, `resource_used`, `tags`, `notes`, `mastery_level`, and `date_studied`[dsa/forms.py13-22](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/forms.py#L13-L22)
- **Notes Field Widget:** Uses `forms.HiddenInput` with `id="notes-hidden"` to capture the HTML output generated by the Quill editor [dsa/forms.py35-37](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/forms.py#L35-L37)

```mermaid
sequenceDiagram
    participant User as "User Browser"
    participant View as "dsa_create_view / dsa_edit_view"
    participant Form as "DSAConceptForm"
    participant Quill as "Quill Editor JS"
    participant DB as "PostgreSQL DB"
    User->>View: GET /dsa/new/ or /dsa/<uuid:pk>/edit/
    View->>Form: Instantiate with user=request.user
    Form-->>View: Render form with user-scoped Tag queryset
    View-->>User: Render new.html or edit.html
    Note over User,Quill: User types notes and submits form
    User->>Quill: onsubmit trigger syncs innerHTML
    Quill->>User: document.getElementById('notes-hidden').value = quill.root.innerHTML
    User->>View: POST form payload (including hidden notes HTML)
    View->>Form: Bind request.POST to DSAConceptForm
    Form->>DB: Save concept instance and M2M tags
```

*Sources: `dsa/forms.py:1-45`[dsa/forms.py1-45](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/forms.py#L1-L45)`dsa/templates/dsa/new.html:24-115`[dsa/templates/dsa/new.html24-115](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/new.html#L24-L115)`dsa/templates/dsa/edit.html:24-118`[dsa/templates/dsa/edit.html24-118](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/edit.html#L24-L118)*

---

## 3. URL Routing and View Controllers

The `dsa` app implements standard CRUD endpoints protected by `@login_required` decorators and scoped exclusively to `request.user`.

### URL Patterns (`dsa/urls.py`)

- `""` -> `views.dsa_list_view` (name: `list`) [dsa/urls.py8](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/urls.py#L8-L8)
- `"new/"` -> `views.dsa_create_view` (name: `create`) [dsa/urls.py9](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/urls.py#L9-L9)
- `"<uuid:pk>/"` -> `views.dsa_detail_view` (name: `detail`) [dsa/urls.py10](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/urls.py#L10-L10)
- `"<uuid:pk>/edit/"` -> `views.dsa_edit_view` (name: `edit`) [dsa/urls.py11](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/urls.py#L11-L11)
- `"<uuid:pk>/delete/"` -> `views.dsa_delete_view` (name: `delete`) [dsa/urls.py12](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/urls.py#L12-L12)

### View Flow Architecture

[Flowchart Diagram]

*Sources: `dsa/urls.py:1-13`[dsa/urls.py1-13](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/urls.py#L1-L13)`dsa/views.py:1-91`[dsa/views.py1-90](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/views.py#L1-L90)*

---

## 4. Templates and Design System Styling

The DSA module relies on custom stylesheets for dark-theme form elements (`dsa.css`) and structured rich-text output rendering (`notes.css`).

### Template Catalog

- **`dsa/list.html`**: Displays study sessions in a tabular format featuring a mastery-level dropdown filter, empty state handling, and click-to-view table rows [dsa/templates/dsa/list.html11-96](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/list.html#L11-L96)
- **`dsa/new.html` & `dsa/edit.html`**: Form views featuring CDN-hosted Quill dark theme scripts and a pre-submit DOM hook that copies Quill's root HTML into the hidden input [dsa/templates/dsa/new.html24-115](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/new.html#L24-L115)[dsa/templates/dsa/edit.html24-118](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/edit.html#L24-L118)
- **`dsa/detail.html`**: Displays individual concept details, action triggers (edit/delete buttons), metadata sidebar, and rich notes rendered via the `|safe` filter within `.notes-content`[dsa/templates/dsa/detail.html11-95](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/detail.html#L11-L95)

### Styling Integration (`dsa.css` & `notes.css`)

- **`dsa.css`**: Defines form group layout variables, dark-mode input focus states, and specific CSS classes (`.mastery-not_started`, `.mastery-learning`, `.mastery-comfortable`, `.mastery-mastered`) that style badge backgrounds and borders [static/css/dsa.css1-83](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/dsa.css#L1-L83)
- **`notes.css`**: Provides Quill toolbar customization rules (`#quill-editor`) and typography rules for `.notes-content` elements (headers, lists, blockquotes, syntax pre/code blocks) [static/css/notes.css1-150](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/notes.css#L1-L150)

*Sources: `dsa/templates/dsa/list.html:1-98`[dsa/templates/dsa/list.html1-97](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/list.html#L1-L97)`dsa/templates/dsa/new.html:1-116`[dsa/templates/dsa/new.html1-115](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/new.html#L1-L115)`dsa/templates/dsa/edit.html:1-120`[dsa/templates/dsa/edit.html1-119](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/edit.html#L1-L119)`dsa/templates/dsa/detail.html:1-96`[dsa/templates/dsa/detail.html1-95](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/templates/dsa/detail.html#L1-L95)`static/css/dsa.css:1-84`[static/css/dsa.css1-83](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/dsa.css#L1-L83)`static/css/notes.css:1-151`[static/css/notes.css1-150](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/notes.css#L1-L150)*

---

# 4-Interview-Preparation-Modules

# Interview Preparation Modules
Relevant source files
- [coding_questions/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py)
- [interview_questions/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py)
- [system_design/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py)

The Interview Preparation modules encompass three distinct Django applications: `interview_questions`, `coding_questions`, and `system_design`. Together, these applications provide a structured environment to log, categorize, and review non-algorithmic preparation materials such as behavioral questions, mock coding prompts, and large-scale architecture scenarios. All three modules leverage user-scoped querysets, many-to-many tag relationships, and a shared rich-text editing pattern.

For detailed breakdowns, see the child pages:

- [Interview Questions](/Nashiol/LeetLog/4.1-interview-questions)
- [Coding Challenges](/Nashiol/LeetLog/4.2-coding-challenges)
- [System Design](/Nashiol/LeetLog/4.3-system-design)

Sources: [interview_questions/views.py11-16](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L11-L16)[coding_questions/views.py11-16](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py#L11-L16)[system_design/views.py11-16](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L11-L16)

---

## 4.1. Interview Questions

The `interview_questions` app tracks behavioral and technical non-coding questions encountered during interview loops. It provides list, create, detail, edit, and delete function-based views protected by the `@login_required` decorator [interview_questions/views.py10-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L10-L81)

For comprehensive documentation on the `InterviewQuestion` model fields, custom forms, URL routing, and templates, see [Interview Questions](/Nashiol/LeetLog/4.1-interview-questions).

Sources: [interview_questions/views.py1-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L1-L81)

---

## 4.2. Coding Challenges

The `coding_questions` app manages mock coding interview challenges, supporting fields for repository links, problem statements, and solutions. The creation and editing views handle multi-value tag selections alongside rich-text input [coding_questions/views.py20-66](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py#L20-L66)

For detailed information on the `CodingQuestion` model, repository URL validation, forms, views, and Quill integration templates, see [Coding Challenges](/Nashiol/LeetLog/4.2-coding-challenges).

Sources: [coding_questions/views.py1-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py#L1-L81)

---

## 4.3. System Design

The `system_design` app handles architecture and scale-design questions, allowing users to catalog system components, trade-offs, and company-specific tags [system_design/views.py11-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L11-L81)

For full details on the `SystemDesign` model, collapsible list UI views, forms, and templates, see [System Design](/Nashiol/LeetLog/4.3-system-design).

Sources: [system_design/views.py1-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L1-L81)

---

## 4.4. Shared Quill Rich-Text Form Pattern

Across all three interview preparation apps, rich-text note fields are powered by a shared pattern integrating Django ModelForms with QuillJS. Form submissions route through standard HTTP POST handlers that validate user ownership before persisting model instances and associated many-to-many tag relations [interview_questions/views.py20-34](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L20-L34)[coding_questions/views.py20-34](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py#L20-L34)[system_design/views.py20-34](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L20-L34)

Sources: [interview_questions/views.py20-33](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L20-L33)[coding_questions/views.py20-33](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py#L20-L33)[system_design/views.py20-33](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L20-L33)

---

# 4.1-Interview-Questions

# Interview Questions
Relevant source files
- [interview_questions/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/admin.py)
- [interview_questions/forms.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/forms.py)
- [interview_questions/migrations/0001_initial.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/migrations/0001_initial.py)
- [interview_questions/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/models.py)
- [interview_questions/templates/interview_questions/detail.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/detail.html)
- [interview_questions/templates/interview_questions/edit.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/edit.html)
- [interview_questions/templates/interview_questions/list.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/list.html)
- [interview_questions/templates/interview_questions/new.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/new.html)
- [interview_questions/urls.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/urls.py)
- [interview_questions/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py)
- [static/css/interview.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/interview.css)

The `interview_questions` app provides a dedicated space within LeetLog for logging, reviewing, and organizing common behavioral and technical interview questions along with model answers and rich-text notes. This section documents the underlying `InterviewQuestion` model, form handling with Quill.js integration, view controllers, URL routing, and templates.

---

## 1. Model Architecture and Database Schema

The core persistence unit is the `InterviewQuestion` model defined in `interview_questions/models.py`. It uses a UUID primary key and enforces a user-scoped relationship via a foreign key to the authentication user model [interview_questions/models.py7-22](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/models.py#L7-L22)

### Model Fields & Metadata

- `id`: A `UUIDField` serving as the primary key (`uuid.uuid4`, non-editable) [interview_questions/models.py8-12](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/models.py#L8-L12)
- `user`: A `ForeignKey` referencing `settings.AUTH_USER_MODEL` with `on_delete=models.CASCADE` and `related_name="interview_questions"`[interview_questions/models.py13-17](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/models.py#L13-L17)
- `question`: A `CharField` with a maximum length of 255 characters [interview_questions/models.py18](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/models.py#L18-L18)
- `answer`: A `TextField` storing the structured response or model answer [interview_questions/models.py19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/models.py#L19-L19)
- `notes`: An optional `TextField` (blank allowed) storing HTML-formatted annotations from the Quill editor [interview_questions/models.py20](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/models.py#L20-L20)
- `tags`: A `ManyToManyField` pointing to `"tags.Tag"` with `blank=True` and `related_name="interview_questions"`[interview_questions/models.py21](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/models.py#L21-L21)
- `created_at`: A `DateTimeField` capturing the creation timestamp automatically (`auto_now_add=True`) [interview_questions/models.py22](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/models.py#L22-L22)

The model specifies default query ordering by descending creation timestamp (`["-created_at"]`) and implements a `__str__` method returning the question string [interview_questions/models.py24-28](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/models.py#L24-L28)

*Sources: [interview_questions/models.py1-28](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/models.py#L1-L28)[interview_questions/migrations/0001_initial.py18-31](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/migrations/0001_initial.py#L18-L31)*

---

## 2. Form Processing and Rich-Text (Quill) Integration

Data entry and validation are handled by `InterviewQuestionForm`, which inherits from `forms.ModelForm`[interview_questions/forms.py6-7](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/forms.py#L6-L7)

### Form Initialization and Queryset Filtering

During initialization, the form accepts an optional `user` argument [interview_questions/forms.py7](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/forms.py#L7-L7) If a user instance is supplied, the `tags` field queryset is dynamically restricted to only those tags owned by the requesting user [interview_questions/forms.py9-11](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/forms.py#L9-L11)

*Sources: [interview_questions/forms.py6-12](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/forms.py#L6-L12)*

### Field Widgets & Custom Styling

The form maps fields to specific widgets defined in `InterviewQuestionForm.Meta`:

- `question`: Rendered as a `forms.TextInput` with class `form-input` and a placeholder prompt [interview_questions/forms.py21-25](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/forms.py#L21-L25)
- `answer`: Rendered as a `forms.Textarea` (`rows=6`, `form-input`) [interview_questions/forms.py26-30](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/forms.py#L26-L30)
- `tags`: Rendered as a `forms.SelectMultiple` with `form-input` styling [interview_questions/forms.py31-33](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/forms.py#L31-L33)
- `notes`: Bound to a `forms.HiddenInput` with id `notes-hidden`[interview_questions/forms.py34-37](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/forms.py#L34-L37) to bridge the Quill.js rich-text editor DOM state with the Django backend form submission.

*Sources: [interview_questions/forms.py1-37](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/forms.py#L1-L37)[interview_questions/templates/interview_questions/new.html24-95](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/new.html#L24-L95)*

---

## 3. URL Dispatcher and View Controller Logic

The app defines a dedicated URL namespace (`app_name = "interview_questions"`) mapped across five core endpoints [interview_questions/urls.py5-13](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/urls.py#L5-L13)

### URL Mapping Table

| Route Pattern | View Function | URL Name | HTTP Methods | Description |
| --- | --- | --- | --- | --- |
| `""` | `interview_list_view` | `list` | GET | Displays all interview questions owned by the user [interview_questions/urls.py8](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/urls.py#L8-L8)[interview_questions/views.py10-16](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L10-L16) |
| `"new/"` | `interview_create_view` | `create` | GET, POST | Renders and processes the new question form [interview_questions/urls.py9](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/urls.py#L9-L9)[interview_questions/views.py20-33](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L20-L33) |
| `"<uuid:pk>/"` | `interview_detail_view` | `detail` | GET | Renders detail view for a specific question UUID [interview_questions/urls.py10](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/urls.py#L10-L10)[interview_questions/views.py37-43](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L37-L43) |
| `"<uuid:pk>/edit/"` | `interview_edit_view` | `edit` | GET, POST | Handles updates to an existing question [interview_questions/urls.py11](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/urls.py#L11-L11)[interview_questions/views.py47-66](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L47-L66) |
| `"<uuid:pk>/delete/"` | `interview_delete_view` | `delete` | POST | Deletes the question instance [interview_questions/urls.py12](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/urls.py#L12-L12)[interview_questions/views.py70-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L70-L81) |

*Sources: [interview_questions/urls.py1-13](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/urls.py#L1-L13)[interview_questions/views.py1-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L1-L81)*

### View Implementation Details

All views are protected by the `@login_required` decorator [interview_questions/views.py10-70](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L10-L70)

- **`interview_list_view`**: Filters `InterviewQuestion.objects.filter(user=request.user)` and renders `interview_questions/list.html`[interview_questions/views.py11-16](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L11-L16)
- **`interview_create_view`**: Instantiates `InterviewQuestionForm(request.POST, user=request.user)` on `POST`. On valid submission, commits with `user=request.user`, invokes `form.save_m2m()`, triggers a success message via `messages.success`, and redirects to `interview_questions:list`[interview_questions/views.py20-33](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L20-L33)
- **`interview_detail_view` & `interview_edit_view`**: Retrieve objects securely using `get_object_or_404(InterviewQuestion, pk=pk, user=request.user)`[interview_questions/views.py38-52](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L38-L52) Edit operations bind `instance=question` to the form [interview_questions/views.py54-60](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L54-L60)

*Sources: [interview_questions/urls.py1-13](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/urls.py#L1-L13)[interview_questions/views.py1-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/views.py#L1-L81)*

---

## 4. Template Layer and User Experience Design

The templates reside in `interview_questions/templates/interview_questions/` and extend the global layout (`base.html`) [interview_questions/templates/interview_questions/list.html1](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/list.html#L1-L1) They incorporate custom styles from `static/css/interview.css`[interview_questions/templates/interview_questions/list.html7](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/list.html#L7-L7) and Quill.js CDN assets (`v1.3.7`) for rich text editing [interview_questions/templates/interview_questions/new.html8-9](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/new.html#L8-L9)

### List Template (`list.html`)

The list view renders an interactive accordion using native HTML `<details>` and `<summary>` elements styled as `.hud-card` containers [interview_questions/templates/interview_questions/list.html27-28](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/list.html#L27-L28) Each card exposes:

- The primary question heading [interview_questions/templates/interview_questions/list.html31](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/list.html#L31-L31)
- Creation timestamp badge [interview_questions/templates/interview_questions/list.html34](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/list.html#L34-L34)
- Collapsible answer block with `whitespace-pre-wrap` styling [interview_questions/templates/interview_questions/list.html41](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/list.html#L41-L41)
- Conditional rich notes rendered using the `|safe` filter [interview_questions/templates/interview_questions/list.html44-49](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/list.html#L44-L49)
- Action buttons for editing and deleting [interview_questions/templates/interview_questions/list.html51-65](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/list.html#L51-L65)

*Sources: [interview_questions/templates/interview_questions/list.html27-37](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/list.html#L27-L37)*

### New and Edit Templates (`new.html` / `edit.html`)

Both creation and editing interfaces utilize an 800px container (`max-w-[800px]`) hosting a form wrapped in a surface container [interview_questions/templates/interview_questions/new.html12-23](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/new.html#L12-L23)

Key client-side script behavior initializes Quill with snow theme and custom toolbar configurations (headers, text decoration, colors, lists, code blocks) [interview_questions/templates/interview_questions/new.html81-95](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/new.html#L81-L95) On form submission, the form's `onsubmit` event injector synchronizes the editor HTML back into the hidden input field:

*Sources: [interview_questions/templates/interview_questions/new.html24-98](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/templates/interview_questions/new.html#L24-L98)*

---

## 5. Django Admin Integration

The model is registered in `interview_questions/admin.py` using `admin.ModelAdmin` configuration to facilitate database administration:

*Sources: [interview_questions/admin.py6-14](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/interview_questions/admin.py#L6-L14)*

---

# 4.2-Coding-Challenges

# Coding Challenges
Relevant source files
- [coding_questions/forms.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/forms.py)
- [coding_questions/migrations/0002_codingquestion_tags.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/migrations/0002_codingquestion_tags.py)
- [coding_questions/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py)
- [coding_questions/templates/coding_questions/detail.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/detail.html)
- [coding_questions/templates/coding_questions/edit.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/edit.html)
- [coding_questions/templates/coding_questions/list.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/list.html)
- [coding_questions/templates/coding_questions/new.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/new.html)
- [coding_questions/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py)
- [dsa/migrations/0002_dsaconcept_tags.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dsa/migrations/0002_dsaconcept_tags.py)
- [static/css/coding.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/coding.css)
- [system_design/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py)

## Purpose and Scope

The Coding Challenges module (`coding_questions`) provides functionality for logging open-ended programming challenges, tracking solutions via external repository links (such as GitHub), managing user-scoped tags, and authoring detailed technical notes using the Quill rich-text editor. This document outlines the backend architecture, database models, forms, request views, and frontend template integrations for the `coding_questions` app.

Sources: `coding_questions/models.py:1-30`, `coding_questions/views.py:1-82`

---

## Data Model Architecture

The core data structure is the `CodingQuestion` model, which maintains a one-to-many relationship with the authenticated user and a many-to-many relationship with custom tags.

### Model Definition

`CodingQuestion` is defined in [coding_questions/models.py7-29](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py#L7-L29):

- `id`: A UUID primary key generated via `uuid.uuid4` ([coding_questions/models.py8-12](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py#L8-L12)).
- `user`: A foreign key pointing to `settings.AUTH_USER_MODEL` with cascade deletion ([coding_questions/models.py13-17](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py#L13-L17)).
- `question`: A `TextField` storing the prompt or description of the coding challenge ([coding_questions/models.py18](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py#L18-L18)).
- `repository_link`: A `URLField` pointing to the external repository solution ([coding_questions/models.py19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py#L19-L19)).
- `notes`: A `TextField` storing HTML output from the Quill editor ([coding_questions/models.py20](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py#L20-L20)).
- `date_created`: A `DateField` capturing when the challenge was completed ([coding_questions/models.py21](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py#L21-L21)).
- `tags`: A `ManyToManyField` pointing to `tags.Tag` ([coding_questions/models.py22](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py#L22-L22)), added via migration `[coding_questions/migrations/0002_codingquestion_tags.py:1-19]`.
- `created_at`: A timestamp capturing row creation ([coding_questions/models.py23](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/models.py#L23-L23)).
- `Meta`: Orders instances by `-created_at` (`[coding_questions/models.py:25-26]`).

Sources: `coding_questions/models.py:1-30`, `coding_questions/migrations/0002_codingquestion_tags.py:1-19`

---

## Forms and Validation

The form layer handles user-scoped tag resolution and integration with the Quill rich-text editor via a hidden input field.

### Form Implementation

`CodingQuestionForm` is defined in [coding_questions/forms.py6-42](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/forms.py#L6-L42):

- **User-Scoped Tags**: The `__init__` method accepts a `user` argument and restricts the `tags` queryset to those owned by the authenticated user ([coding_questions/forms.py7-11](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/forms.py#L7-L11)).
- **Widgets**:

- `question`: Rendered as a `Textarea` with class `.form-input` ([coding_questions/forms.py23-27](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/forms.py#L23-L27)).
- `repository_link`: Rendered as a `URLInput` ([coding_questions/forms.py28-31](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/forms.py#L28-L31)).
- `tags`: Rendered as a `SelectMultiple` ([coding_questions/forms.py32-34](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/forms.py#L32-L34)).
- `notes`: Rendered as a `HiddenInput` with id `notes-hidden` ([coding_questions/forms.py35-37](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/forms.py#L35-L37)) to receive content from the Quill editor client-side script.
- `date_created`: Rendered as a `DateInput` with type `date` ([coding_questions/forms.py38-41](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/forms.py#L38-L41)).

Sources: `coding_questions/forms.py:1-42`

---

## Views and Request Lifecycle

All views enforce authentication using the `@login_required` decorator and restrict querysets to the active user (`request.user`).

### View Handlers

The views in [coding_questions/views.py1-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py#L1-L81) manage the full CRUD lifecycle:

- `coding_list_view`: Filters challenges by `request.user` and renders `coding_questions/list.html` ([coding_questions/views.py10-16](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py#L10-L16)).
- `coding_create_view`: Processes POST requests with `CodingQuestionForm`, assigns `request.user`, saves many-to-many relationships, adds a success message, and redirects to the list view ([coding_questions/views.py20-33](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py#L20-L33)).
- `coding_detail_view`: Retrieves a specific challenge via `get_object_or_404` scoped to `request.user` ([coding_questions/views.py37-43](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py#L37-L43)).
- `coding_edit_view`: Handles updates to an existing `CodingQuestion` instance ([coding_questions/views.py47-66](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py#L47-L66)).
- `coding_delete_view`: Deletes a challenge upon a POST request ([coding_questions/views.py70-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py#L70-L81)).

Sources: `coding_questions/views.py:1-82`

---

## UI Templates and Quill Integration

The frontend templates leverage Tailwind CSS tokens and integrate Quill.js via hidden field data-binding.

### Templates Overview

- [coding_questions/templates/coding_questions/list.html1-76](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/list.html#L1-L76): Displays a tabular view of all coding questions with links to external repositories and an empty state card ([coding_questions/templates/coding_questions/list.html65-75](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/list.html#L65-L75)).
- [coding_questions/templates/coding_questions/detail.html1-88](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/detail.html#L1-L88): Renders individual challenge details, safe HTML notes execution ([coding_questions/templates/coding_questions/detail.html57](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/detail.html#L57-L57)), repository link shortcuts, and management actions (edit/delete).
- [coding_questions/templates/coding_questions/new.html1-107](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/new.html#L1-L107) & [coding_questions/templates/coding_questions/edit.html1-111](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/edit.html#L1-L111): Render the form interface containing the `#quill-editor` container element.

### Quill Editor Client-Side Bridge

The form submission serializes the Quill editor's HTML contents into the hidden input field (`#notes-hidden`) via JavaScript event interception:

(`[coding_questions/templates/coding_questions/new.html:24()]$, `[coding_questions/templates/coding_questions/edit.html24](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/edit.html#L24-L24)`)

When editing an existing record, the template populates Quill's root HTML from the hidden field value on load:

([coding_questions/templates/coding_questions/edit.html105-108](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/templates/coding_questions/edit.html#L105-L108))

Styling rules for form inputs, labels, and error text are defined in `[static/css/coding.css:1-54]`.

Sources: `coding_questions/templates/coding_questions/list.html:1-76`, `coding_questions/templates/coding_questions/new.html:1-107`, `coding_questions/templates/coding_questions/edit.html:1-111`, `coding_questions/templates/coding_questions/detail.html:1-88`, `static/css/coding.css:1-54`

---

# 4.3-System-Design

# System Design
Relevant source files
- [coding_questions/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py)
- [dashboard/templates/dashboard/dashboard.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dashboard/templates/dashboard/dashboard.html)
- [static/css/dashboard.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/dashboard.css)
- [static/css/login.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/login.css)
- [static/css/signup.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/signup.css)
- [static/css/system_design.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/system_design.css)
- [system_design/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/admin.py)
- [system_design/forms.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/forms.py)
- [system_design/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py)
- [system_design/templates/system_design/detail.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/detail.html)
- [system_design/templates/system_design/edit.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/edit.html)
- [system_design/templates/system_design/list.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/list.html)
- [system_design/templates/system_design/new.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/new.html)
- [system_design/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py)

## Purpose and Scope

The `system_design` application in LeetLog provides a dedicated tracking space for architectural interview questions, organized and indexed by target companies (e.g., Google, Amazon, Meta). It integrates user-scoped data models, custom ModelForms with user-filtered tag associations, rich-text markdown/HTML editing via Quill.js, and an interactive collapsible list UI using native HTML `<details>` elements.

---

## 1. System Design Data Model

The core persistence layer is defined by the `SystemDesign` model in `system_design/models.py`. It uses UUID primary keys, enforces user-level data isolation via a ForeignKey to the custom user model, and establishes a Many-to-Many relationship with the global `tags.Tag` model.

```
+-------------------------------------------------------------------------+
                    Data Model: SystemDesign
+-------------------------------------------------------------------------+
| uuid4 "id" (PK)                                                         |
| ForeignKey "user" -> AUTH_USER_MODEL                                    |
| TextField "question"                                                    |
| CharField "company" (max_length=255)                                    |
| TextField "answer"                                                      |
| TextField "notes" (blank=True)                                          |
| ManyToManyField "tags" -> tags.Tag                                      |
| DateTimeField "created_at" (auto_now_add=True)                          |
+-------------------------------------------------------------------------+

```

**Model Specification:**

- `id`: Primary key using `models.UUIDField` with `default=uuid.uuid4` and `editable=False`[system_design/models.py8-12](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L8-L12)
- `user`: Ownership link via `models.ForeignKey` to `settings.AUTH_USER_MODEL`, cascading on deletion [system_design/models.py13-17](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L13-L17)
- `question`: Problem statement prompt stored in a `models.TextField`[system_design/models.py18](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L18-L18)
- `company`: Target company identifier stored in a `models.CharField`[system_design/models.py19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L19-L19)
- `answer`: Comprehensive architectural breakdown stored in a `models.TextField`[system_design/models.py20](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L20-L20)
- `notes`: Additional rich-text formatting captured from Quill.js, stored in a `models.TextField`[system_design/models.py21](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L21-L21)
- `tags`: `models.ManyToManyField` targeting `tags.Tag` with `related_name="system_design_questions"`[system_design/models.py22](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L22-L22)
- `created_at`: Timestamp tracking creation order, defaulting to `auto_now_add=True`[system_design/models.py23](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L23-L23)

Sources: [system_design/models.py7-29](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L7-L29)

---

## 2. Forms and Rich-Text Integration

The `SystemDesignForm` subclasses `forms.ModelForm` and dynamically restricts tag selections to those owned by the active user during initialization.

### Quill.js Bridge Architecture

Rich text formatting for the `notes` field is handled via a client-side Quill instance (`#quill-editor`). Upon form submission (`onsubmit`), the HTML contents of the editor are serialized into a hidden input field (`#notes-hidden`), which maps directly to the `notes` model field.

- Form fields configured: `question`, `company`, `tags`, `answer`, `notes`[system_design/forms.py13-21](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/forms.py#L13-L21)
- Widgets customize styling with `.form-input` CSS classes, explicit rows, and placeholders [system_design/forms.py22-43](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/forms.py#L22-L43)

Sources: [system_design/forms.py1-43](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/forms.py#L1-L43)[system_design/templates/system_design/new.html24-105](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/new.html#L24-L105)[system_design/templates/system_design/edit.html24-109](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/edit.html#L24-L109)

---

## 3. View Controllers and Data Flow

All view handlers in `system_design/views.py` are decorated with `@login_required` and enforce user-scoped object retrieval using `request.user`.

| View Function | Route Name | HTTP Methods | Description |
| --- | --- | --- | --- |
| `system_design_list_view` | `list` | `GET` | Fetches all system design questions for `request.user` and renders the list template [system_design/views.py11-16](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L11-L16) |
| `system_design_create_view` | `create` | `GET`, `POST` | Instantiates `SystemDesignForm`, handles M2M saving, and adds a success message [system_design/views.py20-33](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L20-L33) |
| `system_design_detail_view` | `detail` | `GET` | Retrieves a single question matching `pk` and `user`, returning the detail view [system_design/views.py37-43](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L37-L43) |
| `system_design_edit_view` | `edit` | `GET`, `POST` | Binds an existing `SystemDesign` instance to `SystemDesignForm` for updates [system_design/views.py47-66](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L47-L66) |
| `system_design_delete_view` | `delete` | `POST` | Deletes the targeted question record after verification [system_design/views.py70-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L70-L81) |

Sources: [system_design/views.py1-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L1-L81)

---

## 4. UI and Collapsible List Architecture

The system design index page uses a native HTML `<details>` and `<summary>` card pattern (`system_design/templates/system_design/list.html`) styled via `static/css/system_design.css`.

### Collapsible Behavior and Styling

- Default markers are removed using vendor prefixes and custom selectors [static/css/system_design.css61-68](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/system_design.css#L61-L68)
- An expand/collapse rotation is applied to the chevron icon via `.system-design-card[open] .details-icon`[static/css/system_design.css57-59](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/system_design.css#L57-L59)
- Each card surfaces metadata including truncated questions, company tags, and creation dates, with inline edit and delete actions [system_design/templates/system_design/list.html27-71](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/list.html#L27-L71)

Sources: [system_design/templates/system_design/list.html1-87](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/list.html#L1-L87)[static/css/system_design.css1-68](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/system_design.css#L1-L68)

---

# 5-System-Design

# System Design
Relevant source files
- [coding_questions/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/coding_questions/views.py)
- [dashboard/templates/dashboard/dashboard.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/dashboard/templates/dashboard/dashboard.html)
- [static/css/dashboard.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/dashboard.css)
- [static/css/login.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/login.css)
- [static/css/signup.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/signup.css)
- [static/css/system_design.css](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/system_design.css)
- [system_design/admin.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/admin.py)
- [system_design/forms.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/forms.py)
- [system_design/models.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py)
- [system_design/templates/system_design/detail.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/detail.html)
- [system_design/templates/system_design/edit.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/edit.html)
- [system_design/templates/system_design/list.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/list.html)
- [system_design/templates/system_design/new.html](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/new.html)
- [system_design/views.py](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py)

## Purpose and Scope

The `system_design` application in LeetLog provides a dedicated tracking space for architectural interview questions, organized and indexed by target companies (e.g., Google, Amazon, Meta). It integrates user-scoped data models, custom ModelForms with user-filtered tag associations, rich-text markdown/HTML editing via Quill.js, and an interactive collapsible list UI using native HTML `<details>` elements.

---

## 1. System Design Data Model

The core persistence layer is defined by the `SystemDesign` model in `system_design/models.py`. It uses UUID primary keys, enforces user-level data isolation via a ForeignKey to the custom user model, and establishes a Many-to-Many relationship with the global `tags.Tag` model.

```
+-------------------------------------------------------------------------+
                    Data Model: SystemDesign
+-------------------------------------------------------------------------+
| uuid4 "id" (PK)                                                         |
| ForeignKey "user" -> AUTH_USER_MODEL                                    |
| TextField "question"                                                    |
| CharField "company" (max_length=255)                                    |
| TextField "answer"                                                      |
| TextField "notes" (blank=True)                                          |
| ManyToManyField "tags" -> tags.Tag                                      |
| DateTimeField "created_at" (auto_now_add=True)                          |
+-------------------------------------------------------------------------+

```

**Model Specification:**

- `id`: Primary key using `models.UUIDField` with `default=uuid.uuid4` and `editable=False`[system_design/models.py8-12](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L8-L12)
- `user`: Ownership link via `models.ForeignKey` to `settings.AUTH_USER_MODEL`, cascading on deletion [system_design/models.py13-17](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L13-L17)
- `question`: Problem statement prompt stored in a `models.TextField`[system_design/models.py18](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L18-L18)
- `company`: Target company identifier stored in a `models.CharField`[system_design/models.py19](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L19-L19)
- `answer`: Comprehensive architectural breakdown stored in a `models.TextField`[system_design/models.py20](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L20-L20)
- `notes`: Additional rich-text formatting captured from Quill.js, stored in a `models.TextField`[system_design/models.py21](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L21-L21)
- `tags`: `models.ManyToManyField` targeting `tags.Tag` with `related_name="system_design_questions"`[system_design/models.py22](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L22-L22)
- `created_at`: Timestamp tracking creation order, defaulting to `auto_now_add=True`[system_design/models.py23](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L23-L23)

Sources: [system_design/models.py7-29](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/models.py#L7-L29)

---

## 2. Forms and Rich-Text Integration

The `SystemDesignForm` subclasses `forms.ModelForm` and dynamically restricts tag selections to those owned by the active user during initialization.

### Quill.js Bridge Architecture

Rich text formatting for the `notes` field is handled via a client-side Quill instance (`#quill-editor`). Upon form submission (`onsubmit`), the HTML contents of the editor are serialized into a hidden input field (`#notes-hidden`), which maps directly to the `notes` model field.

- Form fields configured: `question`, `company`, `tags`, `answer`, `notes`[system_design/forms.py13-21](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/forms.py#L13-L21)
- Widgets customize styling with `.form-input` CSS classes, explicit rows, and placeholders [system_design/forms.py22-43](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/forms.py#L22-L43)

Sources: [system_design/forms.py1-43](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/forms.py#L1-L43)[system_design/templates/system_design/new.html24-105](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/new.html#L24-L105)[system_design/templates/system_design/edit.html24-109](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/edit.html#L24-L109)

---

## 3. View Controllers and Data Flow

All view handlers in `system_design/views.py` are decorated with `@login_required` and enforce user-scoped object retrieval using `request.user`.

| View Function | Route Name | HTTP Methods | Description |
| --- | --- | --- | --- |
| `system_design_list_view` | `list` | `GET` | Fetches all system design questions for `request.user` and renders the list template [system_design/views.py11-16](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L11-L16) |
| `system_design_create_view` | `create` | `GET`, `POST` | Instantiates `SystemDesignForm`, handles M2M saving, and adds a success message [system_design/views.py20-33](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L20-L33) |
| `system_design_detail_view` | `detail` | `GET` | Retrieves a single question matching `pk` and `user`, returning the detail view [system_design/views.py37-43](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L37-L43) |
| `system_design_edit_view` | `edit` | `GET`, `POST` | Binds an existing `SystemDesign` instance to `SystemDesignForm` for updates [system_design/views.py47-66](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L47-L66) |
| `system_design_delete_view` | `delete` | `POST` | Deletes the targeted question record after verification [system_design/views.py70-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L70-L81) |

Sources: [system_design/views.py1-81](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/views.py#L1-L81)

---

## 4. UI and Collapsible List Architecture

The system design index page uses a native HTML `<details>` and `<summary>` card pattern (`system_design/templates/system_design/list.html`) styled via `static/css/system_design.css`.

### Collapsible Behavior and Styling

- Default markers are removed using vendor prefixes and custom selectors [static/css/system_design.css61-68](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/system_design.css#L61-L68)
- An expand/collapse rotation is applied to the chevron icon via `.system-design-card[open] .details-icon`[static/css/system_design.css57-59](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/system_design.css#L57-L59)
- Each card surfaces metadata including truncated questions, company tags, and creation dates, with inline edit and delete actions [system_design/templates/system_design/list.html27-71](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/list.html#L27-L71)

Sources: [system_design/templates/system_design/list.html1-87](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/system_design/templates/system_design/list.html#L1-L87)[static/css/system_design.css1-68](https://github.com/Nashiol/LeetLog/blob/e89b8d1a/static/css/system_design.css#L1-L68)