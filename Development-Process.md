# Development Process

This project follows the general development guidelines outlined in the VR4VET project.

*   **Agile Workflow**: See [Agile Workflow in VR4VET](LINK_TO_VR4VET_WIKI/Agile-Workflow-in-VR4VET) <!-- TODO: User to replace LINK_TO_VR4VET_WIKI with actual path if possible, or copy content -->
*   **Coding Conventions**: See [Coding Conventions](LINK_TO_VR4VET_WIKI/Coding-Conventions) <!-- TODO: User to replace LINK_TO_VR4VET_WIKI with actual path if possible, or copy content -->
*   **Naming Conventions**: See [Naming convention](LINK_TO_VR4VET_WIKI/Naming-convention) <!-- TODO: User to replace LINK_TO_VR4VET_WIKI with actual path if possible, or copy content -->

## Local Development
*(Add details specific to setting up and running the chat-service locally, e.g., Python version, dependencies, virtual environments, running tests.)*

You can find dependencies in `requirements.txt`.

## Testing
Tests are located in the `tests/` directory and can be run using `pytest`.
See `pytest.ini` for configuration.
Key test files:
* `test_embeddings.py`
* `test_dao.py`
* `test_document_upload.py`
* `test_endpoints.py`

### Test Reporting
While detailed test execution reports are typically managed as part of the continuous integration and testing workflow, the format for such reports, especially for functional and quality requirements, is outlined in the [Test Report Template](../chat-service/docs/architecture/requirements_report.md). This template guides the documentation of test specifics, including requirement IDs, tester, date, duration, evaluation, and other relevant metrics for quality attribute testing.

## Contribution Guidelines
*   Create issues for new features or bugs.
*   Follow the branching strategy (e.g., feature branches from `develop`).
*   Submit Pull Requests for review.
