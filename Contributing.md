# Contributing

We welcome contributions to the Chat-Service! Please follow these guidelines to help us maintain a high-quality codebase and documentation.

## Getting Started

1.  Ensure you have set up your development environment as described in [Setup and Installation](Setup-and-Installation).
2.  Familiarize yourself with the [Architecture](Architecture) of the service.
3.  Check the issue tracker for open tasks or bugs you can work on. If you plan to add a new feature, it's a good idea to open an issue first to discuss it.

## Code Style

*   Follow PEP 8 guidelines for Python code.
*   Use type hinting where appropriate.
*   Write clear and concise comments.
*   Ensure your code is well-tested.

## Workflow

1.  **Fork the repository.**
2.  **Create a new branch** for your feature or bugfix:
    ```bash
    git checkout -b feature/your-feature-name
    # or
    git checkout -b fix/your-bug-fix
    ```
3.  **Make your changes.**
4.  **Write tests** for your changes. Ensure all tests pass:
    ```bash
    pytest
    ```
5.  **Commit your changes** with a clear and descriptive commit message.
6.  **Push your branch** to your fork:
    ```bash
    git push origin feature/your-feature-name
    ```
7.  **Open a Pull Request** against the main repository's `develop` or `main` branch (as per project guidelines).
    *   Provide a clear description of your changes in the PR.
    *   Link to any relevant issues.

## Documentation

*   If you add new features or change existing ones, please update the relevant documentation in this wiki.
*   For API changes, update the [API Reference](API-Reference).

Thank you for contributing!
