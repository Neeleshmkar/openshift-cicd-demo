
# OpenShift CI/CD Demo

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline using:

- GitHub – Source code management
- Jenkins – Continuous integration and delivery
- Jenkins Agent – Pipeline execution
- Red Hat OpenShift 4.22 – Container orchestration
- Containerfile – Container image definition

## Application

A simple web application served using Red Hat UBI NGINX.

## Pipeline Workflow

1. Checkout source code from GitHub.
2. Execute build stages on a dedicated Jenkins agent.
3. Build the container image.
4. Push the image to the OpenShift internal registry.
5. Deploy the application to OpenShift.
6. Verify the application and route.

## Target Namespace

cicd-demo

## Repository

https://github.com/Neeleshmkar/openshift-cicd-demo
