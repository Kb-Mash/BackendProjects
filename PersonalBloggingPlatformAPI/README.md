# Personal Blogging Platform API

A lightweight RESTful backend API for a personal blogging platform. This project is designed to manage articles, authors, and publishing workflows through a clean REST interface.

## Features

- List blog articles with optional filters (date, tags, status)
- Retrieve a single article by ID
- Create new articles
- Update existing articles by ID
- Delete articles by ID
- Designed for easy extension into a full blogging backend

## API Endpoints (Example)

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/articles` | Returns a list of articles, optionally filtered by date, author, or tags |
| GET | `/articles/{id}` | Returns a single article by its ID |
| POST | `/articles` | Creates a new article |
| PUT | `/articles/{id}` | Updates an existing article |
| DELETE | `/articles/{id}` | Deletes an article by ID |

> Note: These endpoints are the intended design for the blog API and can be implemented using your chosen framework.

## Getting Started

1. Install Python 3.12 or later.
2. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:

```bash
python -m pip install -e .
```

Dependencies are declared in `pyproject.toml`.

> If you use `uv`, the lock file `uv.lock` can be used to review exact resolved package versions.

## Development

Run the application locally with:

```bash
python main.py
```

## Tech Stack

- Python 3.12+
- Web framework: Django
- Database: SQLite
- API design: RESTful endpoints with JSON payloads

## Next Improvements

- Add database models for articles, authors, tags, and comments
- Implement authentication and authorization
- Add pagination and search support
- Add unit tests and API tests
- Add OpenAPI / Swagger documentation

## License

This project is open for extension and customization. Add a license file if you want to publish or share this repository.