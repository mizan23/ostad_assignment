# SonarQube + GitHub Actions Assignment

This repository contains a sample Python project integrated with SonarQube analysis through GitHub Actions.

## Project Structure

- `src/math_utils.py`: simple module with arithmetic logic
- `tests/test_math_utils.py`: minimal pytest test suite
- `sonar-project.properties`: SonarQube scanner configuration
- `.github/workflows/sonarqube.yml`: CI workflow for test + SonarQube analysis

## 1) Prepare SonarQube

1. Start or access a SonarQube server.
2. Create a project in SonarQube.
3. Copy your project key from SonarQube and update `sonar.projectKey` in `sonar-project.properties`.
4. Generate a token in SonarQube.

## 2) Configure GitHub Secrets

In your GitHub repository, add these secrets:

- `SONAR_TOKEN`: your SonarQube token
- `SONAR_HOST_URL`: your SonarQube URL (for example `http://localhost:9000` for local, or remote URL)

## 3) Run Locally (optional)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest --cov=src --cov-report=xml
```

## 4) Run in GitHub Actions

1. Push this project to a GitHub repository.
2. Push to `main` branch (or open PR to `main`).
3. Workflow `SonarQube Analysis` will run automatically.

## 5) Verify Report

After the workflow succeeds, open your SonarQube dashboard and verify:

- Bugs
- Code Smells
- Test Coverage
- Maintainability

## 6) Submission

- GitHub repository link: add your repo URL
- SonarQube dashboard screenshot: capture and submit
