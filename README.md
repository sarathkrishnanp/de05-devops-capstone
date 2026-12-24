# End-to-End CI/CD Pipeline for a 3-Tier PHP Application on AWS

## Project Overview

This project demonstrates the implementation of an end-to-end CI/CD pipeline for a PHP web application with a MySQL database using AWS and DevOps tools.

The pipeline automates application checkout, Docker image building, image publishing to Amazon ECR, and deployment to a Kubernetes cluster using Jenkins and Helm.

This project was completed as part of my DevOps Engineering with AWS capstone training.

## Technologies Used

- **Cloud Platform:** AWS EC2, Amazon ECR
- **Version Control:** Git, GitHub
- **CI/CD:** Jenkins
- **Containerization:** Docker
- **Container Orchestration:** Kubernetes (kubeadm)
- **Deployment Management:** Helm
- **Application:** PHP
- **Database:** MySQL 8.0
- **Operating System:** Amazon Linux 2023
- **Configuration:** YAML

## Architecture

The project uses the following workflow:

1. Developer pushes application code to GitHub.
2. Jenkins checks out the source code.
3. Jenkins builds the Docker image.
4. The image is tagged and pushed to Amazon ECR.
5. Jenkins deploys the application to the Kubernetes cluster using Helm.
6. Kubernetes runs the PHP application and MySQL database.
7. The application is accessed through a Kubernetes NodePort service.

## Infrastructure Setup

- One Jenkins EC2 instance for CI/CD automation.
- One Kubernetes control-plane node.
- Two Kubernetes worker nodes.
- Amazon ECR repository for Docker image storage.
- Kubernetes Deployments and Services for application management.
- MySQL database with persistent storage using PV and PVC.

## Key Implementations

- Configured Jenkins pipeline with automated build and deployment stages.
- Integrated GitHub with Jenkins for source code management.
- Built and pushed Docker images to Amazon ECR.
- Configured Kubernetes Deployments, Services and Secrets.
- Used Helm charts to deploy and manage the PHP application.
- Integrated MySQL with persistent storage using PersistentVolumes and PersistentVolumeClaims.
- Troubleshot database connectivity, service discovery and deployment issues.
- Successfully executed the CI/CD pipeline and verified the deployed application.

## Project Outcome

Successfully implemented and tested an automated CI/CD workflow that builds, containerises and deploys a PHP application to a Kubernetes cluster hosted on AWS EC2.

This project provided practical experience in AWS infrastructure, CI/CD automation, containerisation, Kubernetes deployment and application troubleshooting.

## Skills Gained

AWS | DevOps | Jenkins | Docker | Kubernetes | Helm | CI/CD | Linux | GitHub | MySQL

## Project Type

Hands-on DevOps Capstone Project – Entri
