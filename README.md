# django-starter-kit

django-starter-kit is a Django server-rendered operations application for managing companies, customers, inquiries, and inquiry items. It combines a reusable, configuration-driven CRUD layer with a customer-specific dashboard and inquiry-item list.

## Features

- Generates list, detail, create, update, and delete views and URL patterns for models registered in an app's `APP_CONFIG`.
- Builds sidebar navigation from registered CRUD models; models can be omitted from navigation with `nav_hidden`.
- Supports per-model case-insensitive list searches through each model's `SEARCH_FIELDS` attribute. Lists are configured for 25 records per page.
- Uses shared Django templates for CRUD pages and allows app/model-specific templates to override them.
- Discovers inline formsets in an app's `forms.py`; the configured inquiry formset is used when updating an inquiry.
- Provides a dashboard with counts and recent customer and inquiry-item records.
- Includes a login/logout flow using Django's built-in authentication and an admin site.
- Uses Django templates and CSS for the UI; no frontend framework or JavaScript package manager is configured.

## Application behavior

The `customer` app currently registers four models:

- **Company** — company name, type, contact number, and address.
- **Customer** — name, contact details, designation, and an optional company.
- **Inquiry** — customer and inquiry date. New inquiries receive a generated `Q-` number.
- **InquiryItem** — description, optional notes, and a pending/completed status, linked to an inquiry.

Company and customer names are their models' primary keys. Customer-to-company, inquiry-to-customer, and inquiry-item-to-inquiry relationships use protected deletion behavior.

The dashboard reports pending inquiry items, records created within the previous seven days, overall counts, and recent inquiry items and customers. The inquiry-item list has a custom template with All, Pending, and Completed status choices.

## Architecture

`django_starter_kit` is the Django project configuration package. It installs Django's admin, authentication, sessions, messages, and static-files applications along with `login`, `dashboard`, `core`, and `customer`.

The `core` app loads each installed app's optional `app_config.py`. For every model in `APP_CONFIG["crud_models"]`, it creates Django class-based list, detail, create, update, and delete views and corresponding URL patterns. These routes use shared templates under `core/templates/core/`, unless a matching app-specific template exists. The core context processor creates the navigation menu from the same configuration. `SEARCH_FIELDS` defines search targets, and formsets are discovered in each app's `forms.py`.

The `customer` app supplies the business models and `InquiryFormSet`. The `dashboard` app provides the dashboard view and template. The `login` app wraps Django's built-in `authenticate`, `login`, and `logout` functions.

### Routes

- `/admin/` — Django admin.
- `/login/` and `/login/logout/` — login and logout views.
- `/dashboard/` — dashboard.
- CRUD routes are generated for each registered model. For example, the customer list is `/customer/customer/`; its create, detail, update, and delete routes are below that path.

Each generated model route is named from its app and model, for example `customerinquiry_list`.

## Project structure

```text
.
├── .docs/                    # Project notes
├── .gitignore
├── core/
│   ├── admin.py
│   ├── apps.py                # Generates CRUD URL patterns during app startup
│   ├── config_loader.py       # Loads app CRUD configuration
│   ├── context_processors.py  # Builds the dynamic navigation menu
│   ├── mixins.py              # Shared labels and formset discovery
│   ├── models.py              # Abstract base model and display helpers
│   ├── tests.py
│   ├── urls.py                # Dynamic CRUD URL generation
│   ├── views.py               # CRUD view factory and search behavior
│   ├── migrations/
│   ├── static/core/           # CRUD and pagination styles
│   ├── templates/core/        # Shared CRUD pages and partials
│   └── templatetags/          # Navigation active-state tag
├── customer/
│   ├── admin.py
│   ├── apps.py
│   ├── app_config.py          # Models enabled for generated CRUD
│   ├── forms.py               # Inquiry inline formset
│   ├── models.py              # Company, Customer, Inquiry, InquiryItem
│   ├── tests.py
│   ├── views.py
│   ├── migrations/            # Customer model migration
│   ├── static/customer/
│   └── templates/customer/    # Inquiry-item list and inquiry template
├── dashboard/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   ├── views.py
│   ├── migrations/
│   ├── static/dashboard/
│   └── templates/dashboard.html
├── login/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   ├── views.py
│   ├── migrations/
│   └── templates/login/login.html
├── static/                    # Shared stylesheets
├── templates/                 # Shared site shell and search partial
│   └── partials/
├── django_starter_kit/        # Django settings, root URLs, WSGI, and ASGI
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── db.sqlite3                 # Configured local SQLite database path
├── manage.py
└── README.md
```

`db.sqlite3` is ignored by Git and can be created locally by applying migrations. The `inquiry_list copy.html` file in `customer/templates/customer/` does not match the generated template name convention; the custom template currently used by the CRUD list is `inquiryitem_list.html`.

## Technologies and configuration

- Python and Django.
- Django's built-in template engine, authentication, admin, generic views, and static-file support.
- SQLite, configured as the default database in `django_starter_kit/settings.py`.
- CSS stylesheets in the project-level and app-level `static/` directories.

There is no tracked `requirements.txt`, `pyproject.toml`, or frontend dependency manifest. Django is the external Python framework imported by the application; its version is not pinned in the repository. The settings currently enable `DEBUG` and contain a development-only secret key, so the checked-in settings are not suitable for production deployment.

## Installation and setup

Use Python with `pip` installed. From the repository root:

1. Create and activate a virtual environment:

   ```sh
   python -m venv .venv
   ```

   Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   macOS/Linux:

   ```sh
   source .venv/bin/activate
   ```

2. Install Django. No dependency file is provided:

   ```sh
   python -m pip install Django
   ```

3. Apply database migrations:

   ```sh
   python manage.py migrate
   ```

4. Create an account for the Django admin and login flow:

   ```sh
   python manage.py createsuperuser
   ```

5. Start Django's development server:

   ```sh
   python manage.py runserver
   ```

The development server is normally available at `http://127.0.0.1:8000/`. Open `/admin/` to administer the account and `/login/` for the application login form.

## Usage

After migrations, visit `/dashboard/` for the overview. Use the sidebar's model links to browse the registered customer records. A model list provides create and search controls; opening a record provides its detail view and links for editing or deletion. The Inquiry update form includes its related inquiry-item formset.

To expose CRUD pages for another installed app, add an `app_config.py` defining `APP_CONFIG` with a `crud_models` list. Models can define `SEARCH_FIELDS` to enable the generated list search. The core templates can be overridden by adding templates using the app/model naming convention, such as `<app>/<model>_list.html` or `<app>/<model>_update.html`.

## Development notes

- Run Django's configuration checks with `python manage.py check`.
- Run the project test command with `python manage.py test`. The current app `tests.py` files contain only empty `TestCase` scaffolding; no project-specific test cases are implemented.
- The dashboard and generated CRUD views do not currently enforce login checks in their view code. The login form alone should not be treated as access control.
- Before production use, replace the development settings with deployment-appropriate secret, debug, allowed-host, and database configuration.
