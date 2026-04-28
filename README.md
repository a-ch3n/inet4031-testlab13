
Lab 13 – Kubernetes Deployment

INET 4031 – Introduction to Systems

This lab builds on the Docker-based application from Lab 12 and transitions it into a Kubernetes environment using k3s. Instead of using Docker Compose to manage containers, Kubernetes is used to deploy, manage, and maintain the application through a set of defined resources.

⸻

Project Overview

The application is a ticket management system that allows users to view and submit IT support tickets. It follows a three-tier architecture:
	•	a frontend where users interact with the system
	•	a backend API that processes requests
	•	a database that stores ticket data

In this lab, each component is deployed as part of a Kubernetes cluster, allowing the system to be more scalable and reliable.

⸻

Key Changes from Lab 12

The application was moved from a Docker Compose environment to Kubernetes. Instead of running containers manually, Kubernetes now manages them using Deployments, Services, and a PersistentVolumeClaim. Environment variables previously stored in a .env file are now managed using Kubernetes Secrets.

This transition introduces:
	•	automated container management
	•	improved reliability through self-healing
	•	persistent storage for the database
	•	better separation of system components

⸻

Deployment

The application is deployed using Kubernetes manifests located in the k8s directory. These manifests define how each component should run within the cluster, including the database, backend API, and frontend web server.

⸻

Accessing the Application

Once all components are running, the application can be accessed through a web browser using the NodePort assigned by Kubernetes. The dashboard allows users to view existing tickets and interact with the system.

⸻

Database Initialization

The database is initialized using a provided SQL file that creates the required tables and inserts sample ticket data. This step ensures the application has data available for testing and verification.

⸻

Verification

To confirm the application is working correctly, the following should be true:
	•	all pods (web, app, db) are running
	•	the frontend loads successfully in the browser
	•	the health endpoint confirms the API is connected to the database
	•	ticket data can be retrieved successfully

A provided check script can be used to validate that all required components and functionality are working as expected.

⸻

Self-Healing

One of the key features demonstrated in this lab is Kubernetes self-healing. When a pod is manually deleted, Kubernetes automatically creates a replacement pod to maintain the desired state defined in the Deployment. This ensures the application remains available without manual intervention.

⸻

Summary

This lab demonstrates how a containerized application can be deployed and managed using Kubernetes. It highlights the benefits of orchestration, including fault tolerance, scalability, and automated recovery. The transition from Docker Compose to Kubernetes provides a practical introduction to real-world DevOps and cloud-native application deployment.
