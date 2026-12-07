## December 6, 2026 — Python Logging & Debugging

### Today's Focus
Practiced structured logging in Python to improve debugging and application monitoring.

### Key Learnings
- Understood the purpose of Python's built-in `logging` module.
- Learned the difference between DEBUG, INFO, WARNING, ERROR, and CRITICAL log levels.
- Practiced replacing simple print statements with structured logging.
- Used logging messages to track application execution.
- Explored how logs help identify errors and understand application behaviour.

### Practical Implementation
Created a Python logging workflow to:
- Record application events.
- Display informative execution messages.
- Track warnings and errors.
- Improve debugging and maintainability.

### Key Takeaway
Logging makes applications easier to debug, monitor, and maintain in real-world development environments.

**Today's Progress:** Practiced structured logging, debugging fundamentals, and application monitoring.
# December 7, 2026 — Python Configuration Management

## Topic: Environment Variables & `.env` Files

### Today's Learning
- Learned how environment variables store application configuration separately from source code.
- Understood the purpose of `.env` files in Python projects.
- Explored using the `python-dotenv` library to load environment variables.
- Learned how to access configuration values using `os.getenv()`.
- Understood why API keys, database credentials, and secret tokens should not be hardcoded.
- Learned the difference between `.env` and `.env.example`.
- Practiced validating required configuration values before application startup.
- Understood how to add `.env` to `.gitignore` to prevent accidental exposure of secrets.

### Practical Workflow
1. Install and import `python-dotenv`.
2. Create a local `.env` file for development configuration.
3. Load environment variables using `load_dotenv()`.
4. Read configuration through `os.getenv()`.
5. Validate required variables.
6. Keep real secrets out of GitHub.
7. Provide a safe `.env.example` template for project setup.

### Key Takeaway
Environment-based configuration makes Python applications easier to maintain, safer to deploy, and more flexible across development and production environments.

### Skills Practiced
Python | Environment Variables | Configuration Management | dotenv | Git Security | Application Setup
