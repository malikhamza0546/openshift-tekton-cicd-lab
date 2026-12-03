# OpenShift Tekton CI/CD Pipeline – Python Application Deployment

![OpenShift](https://img.shields.io/badge/OpenShift-Container%20Platform-red?logo=redhatopenshift)
![Tekton](https://img.shields.io/badge/Tekton-CI%2FCD-blue?logo=tekton)
![Python](https://img.shields.io/badge/Python-3.9-3776AB?logo=python)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Container%20Orchestration-326CE5?logo=kubernetes)
![Git](https://img.shields.io/badge/Git-Version%20Control-F05032?logo=git)
![CI/CD](https://img.shields.io/badge/DevOps-CI%2FCD-success)

## Project Overview

This project demonstrates the implementation of an automated **CI/CD pipeline using Red Hat OpenShift Pipelines (Tekton)** to build, test, and deploy a Python application.

The pipeline automates the software delivery process, starting with workspace preparation and source code retrieval, followed by code quality checks, automated testing, container image building, and application deployment.

The project uses Tekton Tasks and Pipelines to define and orchestrate the different stages of the CI/CD workflow.

The main objective was to understand how modern DevOps practices automate application delivery using Kubernetes-native CI/CD tools.

### Main Pipeline Stages

- **Workspace Cleanup:** Prepares the workspace before execution.
- **Git Clone:** Retrieves application source code from GitHub.
- **Code Linting:** Uses Flake8 to identify Python code quality and style issues.
- **Unit Testing:** Executes automated tests using Nose.
- **Container Image Build:** Uses Buildah to build the application container image.
- **Image Push:** Pushes the generated image to the internal OpenShift registry.
- **Application Deployment:** Deploys the newly built image to OpenShift.
- **Verification:** Checks application deployment and runtime logs.

---

## Project Objectives

The main objectives of this project are:

- Understand Kubernetes-native CI/CD using OpenShift Pipelines.
- Learn the fundamentals of Tekton Tasks and Pipelines.
- Configure and manage pipeline workspaces.
- Integrate GitHub repositories into automated pipelines.
- Implement automated Python code quality checks using Flake8.
- Execute unit tests using Nose.
- Build container images using Buildah.
- Push container images to the OpenShift internal registry.
- Automate application deployment through pipeline tasks.
- Understand task dependencies and execution order.
- Troubleshoot pipeline execution and container image issues.
- Verify application deployment using OpenShift Topology and Pod logs.

---

## Architecture

The project follows an automated CI/CD architecture using Tekton within the OpenShift environment.

### CI/CD Pipeline Architecture

```mermaid
flowchart TD
    A[GitHub Repository] --> B[OpenShift Tekton Pipeline]

    B --> C[Workspace Cleanup]
    C --> D[Git Clone]

    D --> E[Flake8 Code Linting]
    E --> F[Nose Unit Testing]

    F --> G[Buildah Image Build]
    G --> H[Push Image to Internal Registry]

    H --> I[OpenShift Deployment]

    I --> J[Deployment]
    J --> K[Application Pod]

    K --> L[Application Logs]
    L --> M[SERVICE RUNNING]
```

### CI/CD Workflow

The pipeline follows this execution sequence:

1. OpenShift starts the Tekton pipeline.
2. The cleanup task prepares the shared workspace.
3. The Git Clone task downloads the Python project from GitHub.
4. Flake8 checks the source code for coding style issues.
5. Nose executes the application's automated unit tests.
6. Buildah builds the application into a container image.
7. The generated image is pushed to the OpenShift internal registry.
8. The deployment task updates OpenShift to use the newly built image.
9. OpenShift creates the application Deployment and Pod.
10. The application logs are checked to verify successful execution.

---

## Repository Structure

The project follows a simple structure separating Tekton pipeline definitions, task configurations, and execution screenshots.

```text
openshift-tekton-cicd-lab/
│
├── README.md
│
├── tasks.yaml
│
├── pipeline.yaml
│
└── screenshots/
    ├── 01-pipeline-success.png
    ├── 02-topology.png
    ├── 03-service-running-logs.png
    ├── 04-workspace-cleanup.png
    ├── 05-git-clone.png
    ├── 06-flake8-linting.png
    ├── 07-nose-unit-testing.png
    ├── 08-buildah-image-build.png
    ├── 09-image-push.png
    └── 10-application-deployment.png
```

*Note: The screenshot filenames above are suggested examples. Add, rename, or remove entries to match your actual screenshots.*

### Directory and File Description

| File / Directory | Description |
|---|---|
| `README.md` | Project documentation and implementation details |
| `tasks.yaml` | Defines the Tekton tasks used in the CI/CD workflow |
| `pipeline.yaml` | Defines the pipeline and execution order of tasks |
| `screenshots/` | Contains screenshots documenting pipeline configuration and execution |

---

## Technologies and Tools

| Technology | Usage |
|---|---|
| Red Hat OpenShift | Kubernetes-based container platform |
| OpenShift Pipelines | CI/CD pipeline implementation |
| Tekton | Task and pipeline orchestration |
| Kubernetes | Container orchestration |
| Python 3.9 | Application runtime and task execution environment |
| Git | Source code version control |
| GitHub | Source code repository |
| Flake8 | Python code linting |
| Nose | Automated unit testing |
| Buildah | Container image building |
| OpenShift Internal Registry | Container image storage |
| YAML | Tekton task and pipeline configuration |

---

# Practical Implementation

## 1. Environment Setup

Started by preparing the OpenShift development environment and creating the project workspace.

The initial setup involved:

- Accessing the OpenShift Developer environment.
- Creating the required project workspace.
- Configuring the Tekton pipeline environment.
- Preparing the YAML configuration files.
- Creating the shared workspace used by pipeline tasks.

The shared workspace allows different tasks to access the application source code and generated files during pipeline execution.

## 2. Workspace Cleanup

Created the initial `cleanup` task to prepare the workspace before retrieving the application source code.

**Challenge encountered:**

The default container image (`alpine:3`) could not be downloaded because the lab registry required authentication credentials that were not available.

**Solution:**

Changed the task's container image to:

```yaml
image: python:3.9-slim
```

This resolved the image availability issue in the lab environment.

The cleanup task was responsible for preparing the workspace for the subsequent pipeline stages.

## 3. Source Code Retrieval – Git Clone

Integrated the `git-clone` task to retrieve the Python application source code from GitHub.

The Git Clone task downloads the repository into the shared pipeline workspace.

**Challenge encountered:**

Initially, the cleanup and Git Clone tasks were executing in parallel instead of following the required execution sequence.

**Solution:**

Configured the task dependencies to ensure the correct execution order:

```text
cleanup → git-clone
```

This ensures the workspace is prepared before the application source code is downloaded.

## 4. Code Quality Checks – Flake8

Integrated Flake8 to perform static code analysis on the Python application.

Flake8 identifies:

- Python coding style violations.
- Formatting issues.
- Unused imports.
- Potential programming errors.
- PEP 8 compliance issues.

**Challenge encountered:**

The Flake8 task initially failed with a `command not found` error because the required package was not installed in the task environment.

**Solution:**

Installed Flake8 directly inside the task execution script:

```bash
pip install flake8
```

Configured the task to execute after Git Clone.

The resulting execution sequence became:

```text
cleanup → git-clone → flake8
```

## 5. Unit Testing – Nose

Integrated the Nose testing framework to execute the Python application's automated unit tests.

Nose provides automated test discovery and execution for Python projects.

**Implementation:**

- Installed the Nose testing framework inside the task.
- Configured the task to access the cloned application source code.
- Executed the automated test suite.
- Added the appropriate task dependency.

The pipeline execution sequence became:

```text
cleanup → git-clone → flake8 → nose
```

This ensures that code quality checks are performed before the unit testing stage.

## 6. Container Image Building – Buildah

Integrated Buildah to build the Python application into a container image.

Buildah is a container image building tool that can create OCI-compatible container images without requiring a Docker daemon.

**Main responsibilities:**

- Access the application source code.
- Build the container image.
- Prepare the image for deployment.
- Push the generated image to the OpenShift internal registry.

This stage connects the application development and testing workflow with container image creation.

## 7. Pushing the Container Image

Configured the pipeline to push the newly generated container image to the OpenShift internal image registry.

The internal registry stores the image so that OpenShift can retrieve it during application deployment.

The pipeline uses the generated container image as the deployment artifact.

## 8. Application Deployment

Created the deployment stage to instruct OpenShift to use the newly built container image.

The deployment task automates the application deployment process.

The deployment stage is responsible for:

- Referencing the newly built container image.
- Creating or updating the application Deployment.
- Starting the application Pod.
- Making the application available within the OpenShift environment.

## 9. Pipeline Execution and Verification

Executed the complete Tekton pipeline and monitored the execution of its individual tasks.

Verified the pipeline execution through the OpenShift Pipelines interface.

The final verification involved:

- Checking successful task execution.
- Confirming the pipeline completed successfully.
- Opening the OpenShift Topology view.
- Locating the `cicd-app` application.
- Accessing the application Pod logs.

## 10. Successful Application Deployment

The final verification was performed by inspecting the application logs.

The following message was observed:

```text
SERVICE RUNNING
```

This confirmed that the application started successfully inside the deployed container.

The successful pipeline execution demonstrated the complete automated workflow, from retrieving the source code to building the container image and deploying the application on OpenShift.

---

## Troubleshooting and Challenges

During implementation, several practical issues were encountered and resolved.

| Challenge | Cause | Solution |
|---|---|---|
| Alpine image download failure | Lab registry authentication requirements | Changed the image to `python:3.9-slim` |
| Incorrect task execution order | Tasks were initially running in parallel | Configured task dependencies |
| Flake8 command not found | Flake8 was not installed in the task environment | Installed Flake8 using pip |
| Nose command not found | Nose was not installed in the task environment | Installed Nose inside the task script |
| Shared workspace dependency | Tasks needed access to the same application source code | Configured pipeline workspace usage |

These troubleshooting activities provided practical experience in understanding container images, task execution environments, pipeline dependencies, and automated CI/CD workflows.

---

## Screenshots and Implementation Evidence

The following screenshots document the practical implementation and successful execution of the project.

### 1. Pipeline Execution

![Pipeline Success](screenshots/01-pipeline-success.png)

Successful execution of the Tekton pipeline and its associated tasks.

### 2. OpenShift Topology

![OpenShift Topology](screenshots/02-topology.png)

The deployed `cicd-app` application visible in the OpenShift Topology view.

### 3. Application Runtime Logs

![Service Running](screenshots/03-service-running-logs.png)

Application logs confirming successful startup with the `SERVICE RUNNING` message.

### Additional Implementation Screenshots

Add your remaining screenshots below to document individual pipeline stages.

| Screenshot | Description |
|---|---|
| `04-workspace-cleanup.png` | Workspace cleanup task |
| `05-git-clone.png` | GitHub source code retrieval |
| `06-flake8-linting.png` | Flake8 code quality task |
| `07-nose-unit-testing.png` | Nose automated testing task |
| `08-buildah-image-build.png` | Container image building |
| `09-image-push.png` | Image push to internal registry |
| `10-application-deployment.png` | OpenShift application deployment |

---

## Practical Skills Demonstrated

Through this project, I gained hands-on experience with:

- OpenShift container platform.
- Kubernetes-native CI/CD pipelines.
- Tekton Tasks and Pipelines.
- YAML-based pipeline configuration.
- Pipeline workspaces and shared storage.
- GitHub repository integration.
- Automated Python code linting.
- Unit testing using Nose.
- Container image building with Buildah.
- OpenShift internal container registry.
- Automated application deployment.
- Pipeline dependency management.
- Troubleshooting container image availability.
- Debugging task execution failures.
- Monitoring application deployments and Pod logs.

## Project Significance

This project demonstrates the practical implementation of a CI/CD workflow using OpenShift Pipelines and Tekton.

It highlights how individual pipeline tasks can be connected to automate different stages of the software delivery lifecycle.

By integrating Git Clone, Flake8, Nose, Buildah, and OpenShift deployment tasks, the project provides practical exposure to automated software testing, container image management, and Kubernetes-based application deployment.

It also establishes a foundation for understanding more advanced DevOps concepts, including CI/CD automation, container orchestration, deployment pipelines, and continuous delivery.

---

**Author:** Muhammad Hamza  
**GitHub:** [malikhamza0546](https://github.com/malikhamza0546)

**Project:** OpenShift Tekton CI/CD Pipeline Lab
