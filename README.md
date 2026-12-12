# Finance Application – Microservices Based Project

## Project Overview

The Finance Application is a web-based financial platform that provides users with different financial services through a single website. It includes SIP Calculator, EMI Calculator, Home Loan Calculator, and Loan Application features.

The application follows a microservices architecture, where different services are developed, containerized, and deployed independently. Docker is used for containerization, Kubernetes manages application deployment, and Jenkins automates the CI/CD pipeline.

## Features

- **Home Page:** Provides navigation to different financial services.
- **SIP Calculator:** Helps users calculate estimated returns on monthly investments.
- **EMI Calculator:** Calculates monthly loan installments.
- **Home Loan Calculator:** Helps users estimate home loan repayments.
- **Loan Application:** Allows users to submit loan application details.
- **Responsive UI:** Provides a user-friendly interface across different devices.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Frontend structure |
| CSS | Frontend styling |
| JavaScript | Application functionality |
| Chart.js | Financial data visualization |
| AWS S3 | Hosting frontend assets |
| Docker | Containerization |
| NGINX | Web server and reverse proxy |
| Kubernetes | Container orchestration |
| Jenkins | CI/CD automation |
| Git & GitHub | Source code management |
| MySQL | Database service |

## Architecture

The project follows a microservices-based architecture.

### Application Flow

1. Users access the application through the main website.
2. NGINX Ingress receives incoming requests.
3. Based on the requested service, Ingress routes traffic to the respective Kubernetes service.
4. Each frontend and backend component runs in its own container.
5. Docker images are used to deploy the application on Kubernetes.
6. Backend services communicate with the MySQL database where required.
7. Jenkins automates the build and deployment process whenever new code is pushed to GitHub.

## Project Services

- Home Frontend
- SIP Calculator Frontend
- SIP Calculator Backend
- EMI Calculator Frontend
- EMI Calculator Backend
- Loan Application Frontend
- Loan Application Backend
- MySQL Database

## CI/CD Pipeline

Jenkins is used to automate the application deployment process.

### Pipeline Workflow

1. Developer pushes code to GitHub.
2. Jenkins detects the code changes.
3. Jenkins pulls the latest source code.
4. Docker images are built.
5. Docker images are tagged.
6. Images are pushed to the container registry.
7. Kubernetes deployments are updated using `kubectl rollout`.
8. Kubernetes manages the updated application containers.

## Kubernetes Deployment

The application is deployed on a Kubernetes cluster.

Kubernetes components used:

- **Pods:** Run application containers.
- **Deployments:** Manage application replicas and updates.
- **Services:** Provide internal communication between microservices.
- **NGINX Ingress:** Routes external traffic to the appropriate application services.

## Repository Structure

Example structure for the frontend service:

```text
b17-proj2/
│
├── Dockerfile
├── index.html
├── style.css
├── script.js
└── default.conf
```

## Docker

The application frontend is containerized using Docker with the NGINX Alpine image.

Docker is used to:
- Build application images.
- Package frontend files and NGINX configuration.
- Run the application inside containers.
- Provide consistent deployment environments.

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding microservices architecture.
- Working with Docker and containerization.
- Deploying applications on Kubernetes.
- Configuring Kubernetes Services and Ingress.
- Implementing Jenkins CI/CD pipelines.
- Managing source code using Git and GitHub.
- Working with AWS S3.
- Understanding application troubleshooting and deployment workflows.

## Conclusion

This project helped me gain hands-on experience with cloud and DevOps technologies. It provided practical knowledge of containerization, orchestration, CI/CD automation, and managing multiple application services in a Kubernetes environment.
