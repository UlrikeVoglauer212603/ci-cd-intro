# TSP Solver

A minimal **Traveling Salesman Problem (TSP)** playground with a simple **web interface** and a **FastAPI backend**.  
You can place points on an interactive map, submit them to the backend, and receive a computed TSP route.

---

## Prerequisites
This project uses [uv](https://docs.astral.sh/uv/) for Python and dependency management.
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Run the Application

### 1) Install dependencies
```bash
uv sync
```
This creates a `.venv`, installs the Python version from `.python-version` if needed, and installs all dependencies (including dev tools) from `uv.lock`.
### 2) Start the backend
`uv run uvicorn app.main:app --reload`
### 3) Open the UI
Navigate to http://localhost:8000/
### API docs
OpenAPI / Swagger UI is available at: http://localhost:8000/docs

## Tests
To run the test suite: `uv run pytest`

To lint: `uv run flake8 app --max-line-length=127`

## Managing dependencies
- Add a runtime dependency: `uv add <package>`
- Add a dev dependency: `uv add --dev <package>`

## Deploy to Azure Container Instances
The `Continuous Integration` workflow runs linting and tests on every push. If they pass, its `deploy` job builds and pushes the image to Azure Container Registry (ACR), tagged with both `latest` and the commit SHA.

Configure these GitHub repository settings before pushing:
1. Add the Actions secrets `AZURE_USERNAME` and `AZURE_PASSWORD` with credentials that can push to ACR. Do not store credentials in the repository.
2. Add the repository variables `AZURE_REGISTRY` (the full login server, such as `<registry>.azurecr.io`) and `AZURE_IMAGE_NAME` (the image name, such as `tsp-solver`).

The `deploy` job is skipped until both repository variables are configured.

The `Deploy to Azure Container Instances` workflow can then be started manually from **Actions → Deploy to Azure Container Instances → Run workflow**. It builds and deploys the image to ACI. Provide the resource group, location, ACR name, image name, container name, and globally unique DNS label as workflow inputs. The workflow uses `AZURE_CREDENTIALS` to log in to Azure and the `AZURE_USERNAME` / `AZURE_PASSWORD` secrets to pull from ACR. The deployed application listens on port `8080`; its Swagger UI is available at `/docs`.

The Swagger UI link for a deployment has the form `http://<ACI-DNS-name>.<location>.azurecontainer.io:8080/docs`. Submit your actual deployment URL in Moodle after the workflow completes.
