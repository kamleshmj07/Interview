# Python Web Frameworks: Django, Flask & FastAPI

See also: [Core_Python_and_OOPs.md](Core_Python_and_OOPs.md), [ASP.NET_and_MVC.md](../C%23%20.Net/ASP.NET_and_MVC.md) (REST, HTTP verbs, MVC).

---

## 1. Django Basics

### Q: What is Django?
- A free, open-source Python web framework that encourages rapid development and clean design.
- Follows the **Model–Template–View (MTV)** architectural pattern.
- Has a built-in ORM, admin site, authentication and migrations.

### Q: Explain the request cycle in Django.
1. The HTTP request passes through the middleware and reaches `urls.py`.
2. `urls.py` forwards it to the matching view in `views.py`.
3. The view gets the data it needs through **models** and passes it to a **template** for formatting.
4. The HTML response goes back through the middleware to the browser.

### Q: Explain the Django project directory structure.
| File | Purpose |
|---|---|
| `manage.py` | Command-line utility to interact with the project |
| `__init__.py` | Marks the directory as a Python package |
| `settings.py` | Project configuration, e.g. database connections |
| `urls.py` | URL routes of the project |
| `wsgi.py` | Entry point used by web servers to serve the project |
| `asgi.py` | The same for asynchronous servers |

### Q: What are `django-admin` and `manage.py`?
- `django-admin` is Django's command-line utility for administrative tasks.
- `manage.py` is created in each project. It does the same, and also sets `DJANGO_SETTINGS_MODULE` to the project's `settings.py`.

**Most used**

| Command | Purpose |
|---|---|
| `startproject` / `startapp` | Create a new project / app |
| `runserver` | Start the development server (default `127.0.0.1:8000`) |
| `makemigrations` | Generate migrations from model changes |
| `migrate` | Apply migrations to the database |
| `createsuperuser` / `changepassword` | Create an admin user / change a password |
| `shell` / `dbshell` | Open a Python shell / database client |
| `test` | Run tests for all installed apps |

**Others**

| Command | Purpose |
|---|---|
| `help`, `version` | Show usage information / the Django version |
| `check` | Inspect the project for common problems |
| `showmigrations`, `sqlmigrate`, `squashmigrations` | List migrations / show a migration's SQL / combine migrations |
| `inspectdb` | Generate models from existing database tables |
| `dumpdata`, `loaddata` | Export data / load data from fixtures |
| `flush`, `sqlflush` | Remove all data / print the SQL that would do it |
| `sqlsequencereset` | Print the SQL to reset sequences for given apps |
| `makemessages`, `compilemessages` | Create / compile translation files (`.po` → `.mo`) |
| `createcachetable` | Create tables for the database cache |
| `diffsettings` | Show differences from the default settings |
| `sendtestemail` | Check that email sending works |
| `testserver` | Run a development server with fixture data |
| `clearsessions` | Remove expired sessions (good as a cron job) |
| `remove_stale_contenttypes` | Remove content types of deleted models |

### Q: What is the default port of the Django development server?
- **8000**

---

## 2. Models

### Q: What are models in Django?
- A class that maps to a database table; each attribute represents a column. Defined in `app/models.py`.
```python
from django.db import models

class Musician(models.Model):
    name = models.CharField(max_length=50)

class SampleModel(models.Model):
    field1 = models.CharField(max_length=50)
    field2 = models.IntegerField()
    field3 = models.AutoField(primary_key=True)
    field4 = models.ForeignKey(Musician, on_delete=models.CASCADE)
```

### Q: What is a Django `Field` class?
- The abstract base class (`django.db.models.Field`) behind every model field.
- It defines the database column type, the default form widget and the validation rules.
- Examples: `CharField`, `DateField`, `DecimalField`, `BooleanField`. Subclass it to create a custom field.

### Q: `OneToOneField` vs `ForeignKey`
| `ForeignKey` | `OneToOneField` |
|---|---|
| Many-to-one (many books, one author) | One-to-one (user and profile) |
| Duplicates allowed | Unique; like `ForeignKey(unique=True)` |
| Reverse access returns a manager (`author.book_set.all()`) | Reverse access returns **one object** (`user.profile`) |

- **Both** require `on_delete` (mandatory since Django 2.0).

### Q: What are the model inheritance styles in Django?
- **Abstract base class** (`abstract = True` in `Meta`): shared fields only; no table for the parent.
- **Multi-table**: each model, including the parent, has its own table, linked by a one-to-one field.
- **Proxy** (`proxy = True`): same table and fields; only the Python-level behaviour changes.

### Q: What is a mixin?
- A small class that adds one reusable behaviour through multiple inheritance; it is not meant to be used alone.
- Example: `class OrderView(LoginRequiredMixin, ListView)`. Put mixins **before** the base view, so the MRO finds them first.

### Q: What are Django signals?
- They let you run a function when certain events happen, e.g. create a profile after a user is saved. Connect them with the `@receiver` decorator.

| Signal | Sent |
|---|---|
| `pre_init` / `post_init` | Before / after a model's `__init__()` |
| `pre_save` / `post_save` | Before / after `save()` |
| `pre_delete` / `post_delete` | Before / after a model or queryset `delete()` |
| `m2m_changed` | When a `ManyToManyField` changes |
| `request_started` / `request_finished` | When an HTTP request starts / finishes |

- The model signals live in `django.db.models.signals`; the request signals in `django.core.signals`.

---

## 3. ORM and Queries

### Q: What is the Django ORM?
- The **Object Relational Mapper** lets you retrieve, save and delete data with Python instead of raw SQL. It is an abstraction layer between the models and the database.

### Q: Common queries
| Task | Code |
|---|---|
| All items | `ModelName.objects.all()` |
| Filter items | `ModelName.objects.filter(field_name="term")` |
| One item | `ModelName.objects.get(id="term")` |
| See the SQL | `print(queryset.query)` |

- `get()` raises `DoesNotExist` if nothing matches and `MultipleObjectsReturned` if more than one row matches. Both are attributes of the model class.
- QuerySets are **lazy**: the database is hit only when you iterate, slice with a step, or call `list()`, `len()`, etc.

### Q: What are Q objects?
- `filter()` joins its conditions with `AND`. `Q` objects also allow `OR` (`|`) and `NOT` (`~`):
  `User.objects.filter(Q(city="Pune") | ~Q(active=True))`

### Q: `select_related` vs `prefetch_related`
| `select_related` | `prefetch_related` |
|---|---|
| One query with a SQL `JOIN` | A separate query per relation, joined in Python |
| `ForeignKey`, `OneToOneField` | `ManyToManyField`, reverse foreign keys |

- Both solve the **N+1 query problem**.

### Q: How can you combine multiple QuerySets in a view?
- **Same model**: `qs1 | qs2`, or `qs1.union(qs2)`. The result is still a QuerySet.
- **Different models**: concatenate them into a list:
```python
from itertools import chain

model1_list, model2_list, model3_list = [1, 2], [3], [4]   # QuerySets in real code
result_list = list(chain(model1_list, model2_list, model3_list))
print(result_list)  # [1, 2, 3, 4]
```

---

## 4. Views and Templates

### Q: What are views in Django?
- A function that takes a web request and returns a web response: HTML, a redirect, a 404 error, XML, an image, etc.
- Two types:
  1. **Function-based views**: simple and explicit.
  2. **Class-based views**: object-oriented and reusable, with built-in generic views (`ListView`, `CreateView`).

### Q: Why is a permanent redirect not always a good option?
- A permanent redirect (**301**) is **cached by browsers** and search engines, possibly for a long time. If you change your mind, users may keep going to the old target.
- Use a temporary redirect (**302**) unless the move is truly permanent. `redirect()` is temporary by default; pass `permanent=True` for a 301.

### Q: What are templates in Django?
- The presentation layer: HTML, CSS and JS with dynamic values supplied by the view.
- A template is rendered with a **context**: variables are replaced by their values and tags are processed.

| Construct | Syntax |
|---|---|
| Variables | `{{ user.name }}` |
| Tags | `{% if user %}…{% endif %}` |
| Filters | `{{ name\|upper }}` |
| Comments | `{# note #}` |

### Q: What is Jinja templating?
- A popular Python templating engine (Jinja2). Flask's default; Django supports it as an option.
- Features:
  - **Sandboxed execution**: safely renders untrusted templates.
  - **HTML escaping**: protects against XSS by escaping `<`, `>` and `&`. Flask turns it on for HTML templates; in plain Jinja2 you must enable `autoescape`.
  - Template inheritance.
  - Usually faster than Django's default engine, and easier to debug.

---

## 5. Authentication, Caching and APIs

### Q: Explain user authentication in Django.
- Django has a built-in system for users, groups, permissions and cookie-based sessions. It handles both **authentication** (who you are) and **authorisation** (what you may do).
- Parts: users, permissions, groups, password hashing, forms, and pluggable backends.
- Typical use: `authenticate()`, `login()`, `@login_required`, `user.has_perm()`.

### Q: Explain the caching strategies in Django.
Caching stores computed results so they need not be processed again: faster responses and less load.

| Backend | Notes |
|---|---|
| **Memcached / Redis** | In-memory and fastest; shared between servers. Redis is built in since Django 4.0 |
| **File system** | Each value is stored as a serialised file |
| **Local memory** | The default; per process and thread-safe |
| **Database** | Works well with a fast, well-indexed database |

- You can cache the whole site, a view (`@cache_page(60)`), a template fragment, or single values (`cache.get` / `cache.set`).

### Q: What is Django REST Framework (DRF)?
- An open-source toolkit on top of Django for building RESTful APIs rapidly.
- Provides serialisers, viewsets and routers, authentication, permissions, throttling and a browsable API.

---

## 6. FastAPI and Choosing a Framework

### Q: What is FastAPI?
- A modern, high-performance Python framework for building APIs, based on type hints.
- Built on **Starlette** (web layer, async) and **Pydantic** (validation).
- Validates requests automatically, generates Swagger/OpenAPI docs at `/docs`, supports `async` and dependency injection.

### Q: Django vs Flask vs FastAPI
| | Django | Flask | FastAPI |
|---|---|---|---|
| Type | Full-stack, "batteries included" | Micro-framework | API framework |
| ORM / admin / auth | Built in | Through extensions | Through libraries |
| Validation and API docs | DRF | Extensions | Built in |
| Best for | Large, database-driven sites | Small apps, prototypes | High-performance and async APIs |
