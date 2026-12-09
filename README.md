# Mark85 Robot Framework Tests

Browser and API-oriented automated tests for the Mark85 task application, implemented with Robot Framework and the Browser library.

## Requirements

- Python
- Node.js
- The application and its API running in a local test environment
- Browser dependencies supported by `robotframework-browser`

## Setup and run

```bash
pip install -r requirements.txt
rfbrowser init
robot -d logs tests/
```

Review `resources/env.resource` and the application configuration before running the suite. Tests may require a reachable database and application-specific test data.
