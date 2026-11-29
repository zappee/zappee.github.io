---
layout: single
title: ""
permalink: /virtualization/
author_profile: false
classes: "wide smaller-text"
sidebar:
  nav: "virtualization_sidebar"
---

## ☁️ Virtualization & Runtime Environments

{% include buy-me-a-coffee-button.md %}

![GitHub User's stars](https://img.shields.io/github/stars/zappee?style=for-the-badge&label=github%20stars)

Welcome to the virtualization hub of **Remal Software**.
This section acts as a central repository for pre-configured runtime environments, and containerization toolkits designed to simplify modern software engineering workflows.

Managing local runtime dependencies can be a major bottleneck in development.
To solve this, the projects hosted here focus on packaging complex server architectures and application runtimes into isolated, lightweight container environments.
Whether you need to spin up standard container clusters, deploy Java microservices, or execute legacy enterprise servers locally, these tools deliver reproducible environments that run seamlessly right out of the box.

#### Explore the ecosystem:
- **[Java-Box](/virtualization/docker/java-box/):** A lightweight Java runtime environment designed to execute compiled JAR files instantly.
- **[Spring-Box](/virtualization/docker/spring-box/):** A pre-configured development stack built for rapid Spring Boot engineering. It bundles the Java runtime, supports a _Database-per-Container_ deployment pattern, and includes built-in _Prometheus_ monitoring with real-time tracking. Additionally, it features an integrated PKI server to dynamically issue and revoke server keys, enabling secure, encrypted HTTPS communication between containers right out of the box. Suitable for both development and production environments.
- **[WebLogic-Box](/virtualization/docker/oracle-weblogic-box/):** A completely isolated environment designed to deploy and test Java EE applications on Oracle WebLogic without complex, manual server installations.
