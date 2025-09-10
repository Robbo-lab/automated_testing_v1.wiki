## Overview

**automated\_testing\_v1** is a Python-based repository designed to demonstrate and implement **GitHub Actions** for automated testing workflows. It provides a simple framework for writing and running tests using Python, and integrates CI/CD pipelines via GitHub's workflow automation.

*   **Repository Owner**: Robbo-lab
*   **Primary Language**: Python
*   **Stars**: 1
*   **Forks**: 2
*   **Last Updated**: 2nd September 2025[[1]](https://github.com/Robbo-lab/automated_testing_v1)(https://github.com/Robbo-lab/automated_testing_v1)

***

## Repository Structure

    automated_testing_v1/
    ├── .github/
    │   └── workflows/
    │       └── python-app.yml
    ├── functions.py
    ├── test_functions.py
    └── README.md

### Key Files

*   **`functions.py`**: Contains core Python functions to be tested.
*   **`test_functions.py`**: Includes unit tests for the functions using `unittest`.
*   **`python-app.yml`**: GitHub Actions workflow file that runs tests automatically on push/pull requests[[2]](https://github.com/Robbo-lab/automated_testing_v1/blob/main/.github/workflows/python-app.yml)(https://github.com/Robbo-lab/automated_testing_v1/blob/main/.github/workflows/python-app.yml).

***

## GitHub Actions Workflow

The repository uses a simple CI pipeline defined in `.github/workflows/python-app.yml`. This workflow:

*   Sets up a Python environment.
*   Installs dependencies.
*   Runs unit tests using `unittest`.

This ensures that any changes pushed to the repository are automatically tested for correctness.

***

## Features

*   Automated testing with GitHub Actions
*   Flowchart visualisation (via Mermaid syntax in README)
*   Simple mathematical expression rendering
*   Collapsible sections and tables for documentation
*   Educational use case for teaching CI/CD concepts

***

## Example Flowchart

```mermaid

 graph TD;
  A[Start] --> B[Run Unit Tests];
  A --> C[Push to GitHub];
  B --> D[Trigger GitHub Actions];
  C --> D; 
```

***

## Sample Math Expression

Inline math using dollar delimiters:

$$3x - 1 + (1 + x)^2$$

***

## Getting Started

1.  Clone the repository:
    ```bash
    git clone https://github.com/Robbo-lab/automated_testing_v1.git
    cd automated_testing_v1
    ```

2.  Run tests locally:
    ```bash
    python -m unittest test_functions.py
    ```

3.  Push changes to trigger GitHub Actions.

***

## Contributors

*   Robbo-lab

***

