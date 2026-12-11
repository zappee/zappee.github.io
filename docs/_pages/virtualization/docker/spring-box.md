---
layout: single
parent: Products
title: ""
permalink: /virtualization/docker/spring-box/
author_profile: false
classes: "wide smaller-text"
sidebar:
  nav: "virtualization_sidebar"
---

## ☁️ Spring Box: Ultimate Spring Boot Runner

![GitHub Repo stars](https://img.shields.io/github/stars/zappee/spring-box?style=flat)
![GitHub top language](https://img.shields.io/github/languages/top/zappee/spring-box)
![GitHub Issues](https://img.shields.io/github/issues/zappee/spring-box)
![GitHub Release](https://img.shields.io/github/v/release/zappee/spring-box)

#### ⭐⭐ Like this project? Support my work by giving it a star on [GitHub](https://github.com/zappee/spring-box){: target="_blank" rel="noopener" } ⭐⭐

{% include buy-me-a-coffee-button.md %}

## Table of Contents
{: .custom-toc-title}

{: .custom-toc-list}
* This list will become the styled glossary
{:toc}
---

### 1) Overview
The **Remal Spring Box** is an open-source development and production platform engineered to simplify the creation, deployment, and monitoring of Java and Spring Boot applications.
It eliminates enterprise boilerplate by offering a fully integrated environment featuring containerized runtimes, databases supporting the database-per-service pattern, data streaming, cluster wide caching, service discovery, centralized configuration, application security, and real-time operational metrics.

### 2) 🚀 Quick Start (TL;DR)

#### 2.1) Spring Boot Integration Quick Start
A minimal `Spring Box` environment includes the following containers:
* **Java Runner:** Runs your Spring Boot application (e.g., `springbox-openjdk-25-postgres-runner`).
* **Private Certificate Authority (PKI):** Issues server certificates (`springbox-private-ca`).
* **Service Registry & Configuration Management:** Registers REST endpoint URLs and manages centralized application configuration (`springbox-hashicorp-consul`).
* **Prometheus:** Monitors the performance of your applications and REST endpoints (`springbox-prometheus`).
* **Hazelcast Cache Platform (Optional):** Provides distributed caching (springbox-hazelcast).

To enable *Spring Box* features in your Java project, apply this minimal Spring Boot configuration:
* HTTPS enabled for embedded Tomcat.
* Application log configuration.
* Spring Boot Health Check endpoints enabled.
* Automatic registration with the Service Registry.
* Hazelcast enabled for Spring Boot application.

##### 2.1.1) Enable HTTPS for embedded Tomcat
```properties
# embedded web server
server.port=8443
server.ssl.bundle=web-server

# spring ssh-bundle configuration
spring.ssl.bundle.jks.web-server.key.alias=${FQDN}
spring.ssl.bundle.jks.web-server.keystore.location=file:/tmp/${FQDN}.p12
spring.ssl.bundle.jks.web-server.keystore.password=changeit
spring.ssl.bundle.jks.web-server.keystore.type=PKCS12
```

##### 2.1.2) Log configuration
```properties
# log configuration
logging.file.name=/logs/@project.name@.log
logging.level.org.springframework.context=WARN
logging.level.org.springframework.web=WARN
logging.level.com.remal=DEBUG
```

##### 2.1.3) Enable Spring Boot health check endpoints
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

##### 2.1.4) Automatic service registration with HashiCorp Consul
* pom.xml
  ```xml
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-consul-discovery</artifactId>
  </dependency>
  ```

* application.properties
  ```properties
  # HashiCorp consul
  spring.cloud.consul.host=${CONSUL_SERVER_HOSTNAME}
  spring.cloud.consul.port=8500
  spring.cloud.consul.discovery.instance-id=${FQDN}
  spring.cloud.consul.discovery.tags=service,${spring.application.version}
  spring.cloud.consul.discovery.scheme=https
  spring.cloud.consul.discovery.health-check-interval=2s
  spring.cloud.consul.discovery.health-check-timeout=2s
  spring.cloud.consul.discovery.health-check-critical-timeout=10s
  spring.cloud.consul.discovery.query-passing=true
  spring.cloud.consul.config.enabled=false
  ```

#### 2.2) Spring Box Demo Quick Start
Already familiar with *Docker* and *Remal Spring Box* and want to jump straight into running the *Spring Box Demo*?
Follow these steps:
1. **Clone the repository**

   ```bash
   git clone https://github.com/zappee/spring-box.git
   cd spring-box
   ```

2. **Prepare the installation archives**
   
   * Download the required server archives [from here](https://drive.google.com/drive/u/0/folders/1RUkp1vwSX0aTdlQ2zgyOUKQexHovHY77){: .src-link target="_blank" rel="noopener" }, host them on your local Tomcat server under `webapps/docker-build`.
   * Configure the paths in [update-binaries.sh](https://github.com/zappee/spring-box/blob/main/update-binaries.sh){: .src-link target="_blank" rel="noopener" }, and run:

     ```bash
     ./update-binaries.sh 1
     ```

3. **Build the Docker images**

   ```bash
   ./sb.sh abcde
   ```

4. **Build the Demo applications**

   ```bash
   cd projects
   mvn clean package
   cd ..
   ```
   
5. **Configure the environment**
   
   Open [remal.com.env](https://github.com/zappee/spring-box/blob/main/projects/remal.com.env){: .src-link target="_blank" rel="noopener" } environment file and set `PROJECT_HOME` to your local repository path (for example, `$HOME/Java/spring-box`).
   
6. **Start the demo stack**

   ```bash
   ./sb.sh s
   ```
   
7. **Generate HTTP traffic (optional)**
   
   Run [projects/bin/traffic-generator.sh](https://github.com/zappee/spring-box/blob/main/projects/bin/traffic-generator.sh){: .src-link target="_blank" rel="noopener" } to simulate realistic HTTP load and inspect real-time metrics.
   
8. **Explore the services & Dashboards**

   Open [projects/index.html](https://htmlpreview.github.io/?https://github.com/zappee/spring-box/blob/main/projects/index.html){: .src-link target="_blank" rel="noopener" } in your browser for a directory of all running endpoints, or jump straight to the [Grafana Dashboard](https://localhost:13093) (admin / password).

**Detailed Guides**
* [How to build the Docker images](#19-how-to-build-the-docker-images)
* [Running the Spring Boot Demo](#20-running-the-spring-boot-demo)

### 3) Context & Problem Statement
Building a modern microservices architecture with Spring Boot requires stitching together dozens of complex infrastructure components:
* Service registries
* Load balancers
* Centralized configuration servers
* Private PKI management, issuing and revoking server certificates
* Secure communication channels
* Encryption key generation
* Distributed caching layers
* Event streaming and message networks
* Containerization and orchestration
* Database servers
* Real-time application monitoring and log history
* Historical infrastructure metrics (CPU load, memory consumption, connection pool sizes, stc.)
* Automated horizontal and vertical scaling
* Distributed cluster level cache
* etc.

Setting this up consistently across local development and production environments often leads to:
* **Configuration drift:** Features working perfectly on a local developer machine but unexpectedly failing in production environments.
* **Architecture overhead:** Significant engineering time spent configuring base infrastructure (Kafka, LDAP, OAuth, Key/Value Store, database, service registry, cache, etc.) rather than writing core business logic.
* **Distributed state challenges:** The complexity of managing databases using the popular database-per-service pattern while keeping primary keys synchronized across isolated instances.
* **"Works on my machine" dilemma:** Environmental gaps between team members' laptops and live clusters that turn environment debugging into a massive time sink.

### 4) The Remal Solution
That’s where the **Remal Spring-Box** comes in.
It bridges this gap by offering a containerized pre-configured set of _Docker_ images that act as ready-to-go building blocks for both local development and production environment.

By abstracting away complex infrastructure, it cuts out configuration overhead entirely.
This lets start-ups and small-to-medium teams to eliminate configuration overhead, stop worrying about setup, and focus on what matters most: shipping features fast.

### 5) Key Benefits
* **Embedded SSH server:** Offers standard secure access to active instances. Running containers can be connected to using native SSH clients, allowing to execute standard shell commands inside the container environments seamlessly.
* **Production-Identical local dev:** Eliminates environmental mismatches entirely. By using the exact same containerized runtime building blocks on local machines and production clusters, if it works on your laptop, it will work in production.
* **Instant feature delivery:** Saves weeks of foundational engineering. Startups and small teams can skip the tedious process of configuring Kafka brokers, security certificates, service registries, cache solutions, etc., and start writing business logic on day one.
* **Plug-and-Play security:** Automates complex network security. The built-in _Private CA Infrastructure_ automatically manages certificates, giving you enterprise-grade, secure service-to-service communication out of the box without manual intervention.
* **Instant observability:**  Built-in time- and counter-based telemetry dashboards to measure real-time endpoint latency, call volumes, and Kafka consumption rates for strict SLA reporting.
* **Architecture evolution:** Designed for zero-downtime scalability. The platform’s modular nature allows you to easily scale services horizontally or vertically, or swap out infrastructure components entirely as your application traffic and business needs grow.
* **Configuration management:** The integrated _Distributed Key/Value Store_ acts as a single source of truth for runtime configurations, making it effortless to manage environment states and synchronize changes across all active instances.
* **Distributed Caching:** The built-in, cluster-wide Hazelcast-based distributed cache solution offered by _Spring-Box_ simplifies the implementation of lightning-fast REST services. It can be used to maintain a persistent request context across separate instances. You can significantly reduce database load by utilizing different caching strategies. By pairing _Spring-Box_ with the _Bucket4j_ library, you can easily implement robust, multi-instance, IP-based rate limiting (throttling) and circuit breakers to protect your API endpoints against DDoS attacks.
  The Hazelcast-based architecture supports three different caching mechanisms: _Embedded Cache_, _Client-Server topology_, and _Near-Cache_:

  ![Supported caching architectures](/assets/images/menu/virtualization/docker/spring-box/hazelcast-caching-strategies.png)

* **Automated load balancing:** The _Distributed Service Registry_ tracks active microservice instances codelessly, dynamically routing traffic and balancing loads across healthy containers without manual network mapping.
* **Automated service registry:** Keeps track of every active microservice automatically, making it easy for containers to find and talk to each other. It gives you a live map of your system and handles load balancing out of the box, so you don't have to manually manage IP addresses or ports.
* **Production-ready Tomcat 10 server:** Provides a fully tuned web server that supports Web 2.0 experiences, single-page apps and native WebSocket support. It is optimized to handle heavy web traffic efficiently, saving you from messing with complex thread pools or server configurations.
* **Self-managed PKI security:** Features a built-in Private Certificate Authority that handles security certificates automatically. It takes care of creating, renewing, and revoking TLS/SSL keys for your containers behind the scenes, giving you encrypted service-to-service communication without any manual work.

  ![TLS certificate lifecycle](/assets/images/menu/virtualization/docker/spring-box/pki-certificate-lifecycle.png){: .centered-image }

* **Ready-to-run demo applications:** Comes with fully functional _Spring Boot_ reference applications that show you exactly how everything fits together. These examples give your team a head start by demonstrating how to use the platform's caching, service discovery, databases, and metrics in a real-world setup.

### 6) Docker Containers in the _Spring Box_ Ecosystem
![Spring-Box image hierarchy](/assets/images/menu/virtualization/docker/spring-box/remal-springbox-image-hierarchy.png){: .centered-image }

### 7) <span class="rect-space color-base"></span> The Spring Box Base Image
Image name: `springbox-base`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/base/base){: .src-link target="_blank" rel="noopener" }

This ultra-minimal `Base image` serves as the foundation for the entire **Remal Spring Box** ecosystem.
It contains only essential system utilities and bootstrap configurations.

#### 7.1) Features
* **Minimal Base OS:**
  * Built on top of a lightweight, highly secure `Alpine Linux` image.
* **System & Access Utilities:**
  * Lightweight Linux tools, including `coreutils`, `curl`, `openssh`, `socat`, `sshpass`.
  * Includes a fully installed and configured embedded SSH server.
* **Environment Configurations:**
  * Uses `Bash` as the default system shell.
  * Provides pre-configured Docker bootstrap entrypoint scripts: `entrypoint.sh` and `wait-for-container.sh`.
  * Offers a shared functions library called `shared.sh`, accessible by all downstream Bash scripts.
* **Container Orchestration:**
  * Manage container startup sequencing and dependencies between container safely with `wait-for-container.sh`.
  * Pre-configures `/docker.init/` and `/docker.startup/` directory structures.
* **Self-Provisioned TLS Certificates:** A dedicated server certificate is automatically generated during the container's initial startup using the [Remal Private Certificate Authority (PKI) Infrastructure](#15--private-certificate-authority-pki-server).
  Applications running inside any _Spring-Box_ container can immediately use this certificate to enable secure communication and data encryption.

We keep this layer footprint as small as possible because it serves as the parent layer for all subsequent images in the ecosystem.
Any Linux package or file added here will cascade down the entire stack, unnecessarily increasing the final size of the production _Spring-Box_ images.

⚠️ _**Important:**_
_Modifying this layer directly impacts every image downstream in the ecosystem._
_Please modify it with caution and only introduce changes that are globally required._

#### 7.2) Configuration highlights
* **Ports used by the container**
  * **SSH Port** (default: `22`):
    The embedded SSH server listens on the default port 22 for safe, remote shell management.
    * User: `root`
    * Password: `password`
    * Connection string: `sshpass -p password ssh -oStrictHostKeyChecking=no root@localhost -p <port>`, where the `port` is mapped to `14012` in the example below.
  * **Readiness signal port** (default: `1331`):
    This port opens automatically once the container has completely initialized and all `init` and `startup` scripts have executed successfully.
    It functions as a health indicator to orchestrate the startup dependency order of your containers.
    The `wait-for-container.sh` script queries this port to block downstream containers from launching until the dependencies are fully ready.
    Without this check, a Spring Boot application would fail immediately, as it strictly requires an active HashiCorp Consul Key/Value Store or a database server during its startup phase.
    Once this check passes, the container triggers the original image entrypoint scripts.

    Misconfiguring this port or its dependencies can cause an infinite port scan loop, preventing your container from booting entirely.

* **Override the container entrypoint**
  To orchestrate your cluster's container startup order, you can utilize the built-in `wait-for-container.sh` utility script.
  This script expects exactly one parameter: the hostname of the target container that your service depends on.
  It queries the **Readiness Signal Port** of that specified container in a loop (polling every 0.5 seconds), safely blocking your container's startup until the dependency is fully online.

  Usage:
  ```yaml
  entrypoint: ["/wait-for-container.sh", "consul.${DOMAIN_NAME}"]
  ```

* **Container lifecycle management**
  The `/docker.init/` and `/docker.startup/` directories manage the lifecycle of all _Spring Box_ containers.
  Using the Linux [`run-parts`](https://www.unix.com/man_page/linux/8/run-parts) tool, the container executes initialization and startup scripts sequentially without hardcoded filenames.
  While downstream layers can easily extend container behavior by adding new scripts, place files carefully to avoid filename conflicts or accidental overrides.
  * **Initialization logic:** Scripts in `docker.init` directory run only **ONCE** during the container's very first boot. They will be skipped on subsequent container restarts.
  * **Startup logic:** Scripts in `docker.startup` directory run **EVERY** time the container starts up, including after restarts and reboots.
  * **Naming convention:**  The lifecycle management scripts must follow the `<id>_<task-short-name>.sh` naming pattern, such as `30101_configure-terminal.sh`.
  * **Script ID ranges:**

    | Docker image | Filename ID range |
    | :--- | :---: |
    | springbox-base | 10000-19999 |
    | springbox-private-ca | 30100-30199 |
    | springbox-hashicorp-vault | 30500-30599 |
    | springbox-hashicorp-consul | 30700-30799 |
    | springbox-hazelcast | 30800-30899 |
    | springbox-prometheus | 40100-40199 |
    | springbox-grafana | 40200-40299 |
    | springbox-tomcat-10 | 50100-50199 |
    | springbox-openjdk-xy | 60100-60199 |
    | springbox-openjdk-xy-postgres-runner | 70200-70299 |
    | springbox-openjdk-xy-runner | 70300-70399 |
    | springbox-openjdk-xy-omni-runner | 70500-70599 |

* **Shutdown tasks execution:**
  Implements an automated lifecycle hook that triggers the `/shutdown-actions.sh` script right before Docker stops the container.
  When using this feature, make sure to give your cleanup tasks enough time to finish completely.

  We highly recommend using the docker `docker stop --timeout 60 <container-id>` command if your shutdown tasks need more time than the default 10 second Docker grace period before a `SIGKILL` is sent.
  Docker's native default timeout before sending a `SIGKILL` is 10 seconds,

* **Container environment variables:**
  These configuration keys are injected directly into the container's runtime environment, becoming active shell variables inside the container so that your application (such as Spring Boot) can seamlessly read them.

  Variables utilized by this image:
  * **SSH_USER** (default: `root`): Defines the primary administrative user account permitted to establish remote secure shell sessions into the container.
  * **SSH_PASSWORD** (default: `password`): Sets the password for the SSH user.
  * **UP_SIGNAL_PORT** (default: `1331`): Configures the specific network readiness port that opens automatically once all bootstrap initialization scripts complete, signaling to downstream containers that this service is fully ready.

### 8) <span class="rect-space color-core"></span> Java Core Runtime Images
Image name: `springbox-openjdk`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/core){: .src-link target="_blank" rel="noopener" }

This image is an extends of our base [Java Base image](#7--the-spring-box-base-image).
The platform supports production-ready runtimes for OpenJDK 11, 17, 21, and 25.

⚠️ _**Important:**_
_These core images are designed to serve as top layer for custom builds and are not recommended for running Java applications (*.jar) directly._
_To deploy and execute your Java applications, we highly recommend using our specialized [Java Runner](#9--java-runner-images) containers._

#### 8.1) Features
This Docker image layer only adds
* Specific OpenJDK installations.
* OpenSSL to deal with keystores.
* Sync Java's truststore with the host OS certificates, so outbound HTTPS connections stay secure and up to date automatically.

#### 8.2) Configuration highlights
* **Container environment variables:**
  These configuration keys are injected directly into the container's runtime environment, becoming active shell variables inside the container so that your application (such as Spring Boot) can seamlessly read them.

  Variables utilized by this image:
  * **JAVA_HOME** (default: `NA`): Defines the absolute file system path to the active OpenJDK installation directory.

#### 8.3) Build
The build process for the `springbox-openjdk` core images use a single unified Dockerfile that dynamically adapts to different Java environments using version-specific environment setup scripts.

The repository contains distinct shell scripts dedicated to configuring the runtime environment for each supported Long-Term Support (LTS) Java version:
* `setenv-openjdk-11.sh`
* `setenv-openjdk-17.sh`
* `setenv-openjdk-21.sh`
* `setenv-openjdk-25.sh`

These scripts handle the specific paths, environment variables, and configurations unique to each Java version during the image build phase.

### 9) <span class="rect-space color-app"></span> Java Runner Images
Image name: `springbox-openjdk-runner`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/application/java-runner){: .src-link target="_blank" rel="noopener" }

The platform supports production-ready Runners for OpenJDK 21 and 25.

The **Java Runner** is an optimized Docker image designed specifically for running containerized Java applications, particularly **Spring Boot** executable JAR files.
Its advanced design accelerates development velocity by providing pre-configured, enterprise-level infrastructure features out of the box.

⚠️ _**Important:**_
_Use this container to deploy and run your Java application as executable JAR._

#### 9.1) Features
* **OpenJDK 21 and 25 ready:** Optimized for running Spring Boot executable JAR files.
* **Cluster-wide HashiCorp Consul integration:** Provides Dynamic Service Discovery, automated application Health Monitoring via Actuator endpoints, and dynamic runtime Configuration Management using the Consul Key/Value store.
* **Cluster-wide Hazelcast integration:** Configured to instantly join to distributed topologies, seamlessly supporting Embedded Cache, Client-Server, and Near-Cache architectures.
* **Built-in Prometheus metrics collector:** Pre-configured to automatically expose application and JVM telemetry, including CPU usage, memory utilization, and REST performance. It fully integrates with [Micrometer](https://micrometer.io) to easily track custom meters, counters, and timers.
* **Prometheus analytics and visualization platform:** Features pre-configured visualization dashboards that transform raw metrics collected by Prometheus into real-time, intuitive charts.

  <div>
    <img src="/assets/images/menu/virtualization/docker/spring-box/prometheus_kafka-consumer-total.png" alt="Prometheus chart" style="width: 49%;" />
    <img src="/assets/images/menu/virtualization/docker/spring-box/prometheus_method-calls-total.png" alt="Prometheus table" style="width: 49%;" />
  </div>

Here is a typical `springbox-openjdk-runner` container configuration.
Don't worry, we will break down the entire Docker Compose setup in the next section.
```yaml
hello-service-1:
    image: springbox-openjdk-25-runner:0.8.2
    container_name: hello-service-1.${DOMAIN_NAME}
    hostname: hello-service-1.${DOMAIN_NAME}
    entrypoint: ["/wait-for-container.sh", "consul.${DOMAIN_NAME}"]
    ports:
        - "14012:22"   # SSH
        - "14013:5005" # JVM debug
        - "14014:8443" # HTTPS
    environment:
        PKI_HOST: pki.${DOMAIN_NAME}
        CONSUL_SERVER_HOSTNAME: consul.${DOMAIN_NAME}
        HAZELCAST_CLUSTER_NAME: remal-dev
        HAZELCAST_CLUSTER_MEMBERS: hazelcast-1.${DOMAIN_NAME}, hazelcast-2.${DOMAIN_NAME}
        JAVA_OPTS: >
            -XX:+UseContainerSupport
            -XX:MaxRAMPercentage=75.0
            -XX:+UseG1GC
            -XX:MaxGCPauseMillis=100
            -XX:+ParallelRefProcEnabled
            -XX:+UseStringDeduplication
            -XX:+HeapDumpOnOutOfMemoryError
            -XX:+ExitOnOutOfMemoryError
            -XX:HeapDumpPath=/heap-dump
    deploy:
        resources:
            limits:
                memory: 256M
    networks:
        - springbox-net
    volumes:
        - $HOME/springbox/volumes/hello-service-1/jar-to-run:/jar-to-run
        - $HOME/springbox/volumes/hello-service-1/logs:/logs
        - $HOME/springbox/volumes/hello-service-1/heap-dump:/heap-dump
```

#### 9.2) Configuration highlights
* **Containers naming convention:**
  It is highly recommended to use the exact same name for both `hostname` and `container_name` to prevent internal network routing conflicts. We use Fully Qualified Domain Names (FQDN) by expanding the container name with a base domain.
  That way container name remains unique per environment. For instance, the production domain can align with the company's officially registered domain name, while development environments can use the developer's nickname.
  This strategy provides massive advantages when working with a _Central Container Runtime System_ that dynamically manages the execution and lifecycle of Docker containers.

  The `${DOMAIN_NAME}` variable can be defined in a dedicated environment file, or as a shell variable, or CI/CD pipeline can provide:
  ```properties
  # arnold.env file
  DOMAIN_NAME=arnold.remal.com
  ```
  You can then spin up the stack using the following command:

  ```bash
  $ docker compose --env-file=arnold.env up
  ```
* **Container Orchestration:** Blocks container execution until pre-requirements and dependencies are fully ready. The `wait-for-container.sh` script expects exactly one parameter: the target container's hostname. It polls the target container's _Readiness Signal Port_ in a loop, safely pausing startup until the service is fully online.

  Example:
  ```bash
  $ wait-for-container.sh "consul.remal.com"
  ```
* **Ports used by the container:**
  The parent image ports were covered previously. Listed below are the extra ports opened specifically by this layer.

  * **HTTP port** (default: `80`): The default exposed HTTP port where Spring Boot REST controller endpoints listen for incoming traffic.
  * **HTTPS port** (default: `8443`): The default exposed HTTPS port where Spring Boot REST controller endpoints listen for incoming traffic.
  * **JVM debug port** (default: `5005`): External Java IDEs (such as IntelliJ IDEA) can utilize this port to attach a remote debugger directly to the running application inside the container.

* **Container environment variables:**
  These configuration keys are injected directly into the container's runtime environment, becoming active shell variables inside the container so that your application (such as Spring Boot) can seamlessly read them.

  Variables utilized by this image:
  * **PKI_HOST** (default: `pki.remal.com`): Specifies the hostname of the _Private PKI Management_ container within the _Spring-Box_ network.
  * **KEYSTORE_HOME** (default: `/tmp`): Path to the directory containing the TLS/SSL certificates used to secure encrypted communication across services.
  * **CONSUL_SERVER_HOSTNAME** (default: `consul.remal.com`): Defines the hostname of the _HashiCorp Consul_ container inside the platform.
  * **HAZELCAST_CLUSTER_NAME** (default: `springbox-dev`): Specifies the unique identifier for the distributed Hazelcast cluster topology. This variable allows the container to seamlessly discover, authenticate, and join the correct cluster network. When deploying multi-tenant environments or multiple independent clusters within the same infrastructure, ensure this name matches across all desired cluster members to prevent accidental node isolation or split-brain scenarios.
  * **HAZELCAST_CLUSTER_MEMBERS** (default: `hazelcast-1.remal.com, hazelcast-2.remal.com`): Defines a comma-separated list of IP addresses or hostnames (with optional ports) representing the cluster members used for initial discovery. The container utilizes this list to bootstrap its connection to the distributed Hazelcast network.
  * **JAVA_OPTS** (default: `-Xms512m -Xmx512m -XX:+UseZGC`): A standard environment variable used to pass crucial startup arguments and optimization flags directly to the Java Virtual Machine (JVM) upon initialization.
  * **JAVA_DEBUG** (default: `true`): If enabled, the `agentlib` JVM argument is automatically added during JVM startup.
  * **JAVA_DEBUG_PORT** (default: `5005`): Specifies the network port where the JVM listens for remote debugger connections. This setting is only active when `JAVA_DEBUG` is set to `true`.
  * **HEALTH_CHECK** (default: `true`): If it is true, a loop polls `HEALTH_CHECK_URI` every 0.5 seconds, blocks execution until the response matches `EXPECTED_HEALTH_CHECK_STATE`, ensuring the Java application is fully loaded before continuing.
  * **HEALTH_CHECK_URI** (default: `https://localhost:8443/actuator/health`): Specifies the URL used to poll the application's status. It is exclusively used by the `wait_for_http_response` Bash function within the `shared.sh` functions library.
  * **EXPECTED_HEALTH_CHECK_STATE** (default: `'\"status\":\"UP\"'`): Used to define the specific string or status code the script looks for to confirm the application is healthy.

    The following diagram illustrates the JVM memory structure and its corresponding configuration flags:

    ![JVM memory space](/assets/images/menu/virtualization/docker/spring-box/jvm-memory-space.png)

* **Container memory limit:**
  In Docker Compose, you can manage memory usage for your containers by defining memory limits and reservations in your `compose.yml` file.
  This helps prevent containers from consuming excessive resources, which can lead to system instability.

  The container memory limits defined here must align precisely with the internal JVM configurations (`JAVA_OPTS` variable).

  ⚠️ _**Important:**_
  _Allocating a memory limit that is too low can prevent the application from starting entirely or cause Java to throw runtime memory exceptions (such as `OutOfMemoryError`)._

* **Docker volume configuration:**
  Docker volumes store persistent data outside a container’s writable disk, ensuring data remains intact even after the container is removed.
  This image uses three Docker volumes to share files between the host machine and the container file system.

  * **/jar-to-run** (host machine to container): The executable Java application `.jar` file must be placed in this folder to be passed into the container for execution. This folder must contain exactly one `.jar` file, as each individual Java container in the _Spring-Box_ ecosystem is designed to execute a single application.
  - **/logs** (container to host machine): Application and server log files generated by the active processes inside the container are streamed out the host machine via this shared folder.
  - **/heap-dump** (container to host machine): This is the place where the JVM outputs binary memory snapshots upon a critical failure.

#### 9.3) Build
The build process for the `springbox-openjdk-runner` images use a single unified Dockerfile that dynamically adapts to different Java environments using version-specific environment setup scripts.

The repository contains distinct shell scripts dedicated to configuring the runtime environment for each supported Long-Term Support (LTS) Java version:
* `setenv-openjdk-21.sh`
* `setenv-openjdk-25.sh`

These scripts handle the specific paths, environment variables, and configurations unique to each Java version during the image build phase.

### 10) <span class="rect-space color-app"></span> Java Runtime with an embedded PostgreSQL server Images
Image name: `springbox-openjdk-postgres-runner`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/application/java-postgres-runner){: .src-link target="_blank" rel="noopener" }

The platform supports production-ready Runners with an embedded PostgreSQL database server for OpenJDK 21 and 25.

This image is an extends of our base [Java Runner images](#9--java-runner-images) layer by adding a pre-installed, and ready-to-use PostgreSQL database server on top of that image.
While everything detailed in the _Java Runner images_ section applies to this image as well, this image requires a few extra configuration steps to operate the embedded database engine.

It is recommended to usie this image if your application requires a dedicated database and follows a _database-per-container_ or _database-per-service_ design pattern.

⚠️ _**Important:**_
_Because this image runs both the Java application and the database server inside a single container, it may require higher memory and CPU allocations._

#### 10.1) Features
* **PostgreSQL database server:** Fully configured and ready for the application inside this container.

Here is a typical `springbox-openjdk-postgres-runner` container configuration:
```yaml
hello-service-1:
    image: springbox-openjdk-25-postgres-runner:0.8.2
    container_name: hello-service-1.${DOMAIN_NAME}
    hostname: hello-service-1.${DOMAIN_NAME}
    entrypoint: ["/wait-for-container.sh", "consul.${DOMAIN_NAME}"]
    ports:
        - "14012:22"   # SSH
        - "14013:5005" # JVM debug
        - "14014:8443" # HTTPS
        - "14015:5432" # PostgreSQL
    environment:
        PKI_HOST: pki.${DOMAIN_NAME}
        CONSUL_SERVER_HOSTNAME: consul.${DOMAIN_NAME}
        HAZELCAST_CLUSTER_NAME: remal-dev
        HAZELCAST_CLUSTER_MEMBERS: hazelcast-1.${DOMAIN_NAME}, hazelcast-2.${DOMAIN_NAME}
        START_DB: true
        DB_APP_DATABASE: default_db
        DB_APP_USER: application
        DB_APP_PASSWORD: password
        JAVA_OPTS: >
            -XX:+UseContainerSupport
            -XX:MaxRAMPercentage=65.0
            -XX:+UseG1GC
            -XX:MaxGCPauseMillis=100
            -XX:+ParallelRefProcEnabled
            -XX:+UseStringDeduplication
            -XX:+HeapDumpOnOutOfMemoryError
            -XX:+ExitOnOutOfMemoryError
            -XX:HeapDumpPath=/heap-dump
    deploy:
        resources:
            limits:
                memory: 512M
    networks:
        - springbox-net
    volumes:
        - $HOME/Java/springbox/volumes/hello-service-1/jar-to-run:/jar-to-run
        - $HOME/Java/springbox/volumes/hello-service-1/logs:/logs
        - $HOME/Java/springbox/volumes/hello-service-1/heap-dump:/heap-dump
        - $HOME/Java/springbox/volumes/hello-service-1/data:/var/lib/postgresql/data
 ```

#### 10.2) Configuration highlights
* **Ports used by the container:**
  The parent image ports were covered previously. Listed below are the extra ports opened specifically by this layer.

  * **PostgreSQL port** (default: `5432`): The standard, default network port used by PostgreSQL relational database system.

* **Container environment variables:**
  These configuration keys are injected directly into the container's runtime environment, becoming active shell variables inside the container so that your application (such as Spring Boot) can seamlessly read them.

  Variables utilized by this image:
  * **POSTGRES_HOME** (default: `/var/lib/postgresql`): Standard environment variable used in containerized environments to define the installation path of the PostgreSQL database server. It serves as a central reference point for scripts, applications, and system paths.
  * **POSTGRES_DATA** (default: `/var/lib/postgresql/data`): Used to specify the absolute path to the directory where the PostgreSQL database stores its actual data files, transaction logs, and configuration files.
  * **POSTGRES_LOG_DIR** (default: `/var/log/postgresql`): Specifies the absolute path to the directory where PostgreSQL runtime logs, error entries, and query logs are stored. Isolating this directory allows for easier troubleshooting, integration with external log rotators, or mounting to high-performance log-aggregation storage.
  * **POSTGRES_CONFIG** (default: `/var/lib/postgresql/data/postgresql.conf`): Specifies the absolute file path for the custom PostgreSQL configuration file.
  * **START_DB** (default: `false`): To trigger or bypass the PostgreSQL database server startup process.
  * **DB_ADMIN_USER** (default: `postgres`): Specifies the username of the PostgreSQL database superuser account.
  * **DB_ADMIN_PASSWORD** (default: `password`): Specifies the password for the PostgreSQL database superuser account.
  * **DB_APP_DATABASE** (default: `app`): Define the name of the application database created at startup.
  * **DB_APP_USER** (default: `application`): Specifies the username that the application layer uses to connect to the database.
  * **DB_APP_PASSWORD** (default: `password`): Specifies the password used by the application layer to authenticate against the database.
* **Docker volume configuration:**
  Docker volumes store persistent data outside a container’s writable disk, ensuring data remains intact even after the container is removed.
  This image requires an extra Docker volume to share files between the host machine and the container file system.

  * **/var/lib/postgresql/data:** Maps the standard, internal directory where PostgreSQL expects to write its data, tables, and system catalogs. It guarantees your PostgreSQL data persists even if the container is stopped, deleted, or upgraded.

### 11) <span class="rect-space color-app"></span> Java Omni Runtime Image
Image name: `springbox-openjdk-omni-runner`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/application/java-omni-runner){: .src-link target="_blank" rel="noopener" }

The platform currently supports production-ready Omni Runners with an embedded PostgreSQL database server exclusively for OpenJDK 21.

The ultimate Omni image extends our [Java Runtime with an embedded PostgreSQL server](#10--java-runtime-with-an-embedded-postgresql-server-images) image.
It is our largest _Java Runner_ image, packed with additional tools and Linux packages required by specialized Java applications.

⚠️ _**Important:**_
_Due to its large size, you should only use this image if your Java application explicitly requires the additional tools and pre-installed packages._

#### 11.1) Features
* **fonts-dejavu Linux package:** This is a system-level TrueType font (.ttf) required by Java graphics engines, reporting libraries (e.g., JasperReports), and PDF/Excel/Word generators (e.g., Apache POI) to render text correctly without crashing.
  If your containerized Java app tries to generate a chart, Excel sheet, or PDF without these fonts installed in the OS layer, it will crash with a `NullPointerException` or an `AWTError` stating that it cannot instantiate the font manager.

### 12) <span class="rect-space color-infra"></span> HashiCorp Consul Integration
Image name: `springbox-hashicorp-consul`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/infrastructure/hcp-consul){: .src-link target="_blank" rel="noopener" }

In the Spring Box ecosystem, HashiCorp Consul acts as an important central component.
This image is an extends of [OpenJDK 25 Core Runtime image](#8--java-core-runtime-images) by adding a pre-installed, and ready-to-use HashiCorp Consul on top of that image.

Consul tracks REST endpoints and infrastructure service URLs, such as Prometheus.
Additionally, Spring Boot applications use Consul’s Key/Value Store to centralize application configuration, ensuring that configuration parameters stay synchronized across all service instances in the cluster.

⚠️ _**Important:**_
_The Consul container must start first in the Spring Box network because Spring Boot applications require a ready-to-use Key/Value Store at startup to read their configuration parameters._
_Consul must be fully operational before any Spring Boot applications start in the Runner containers._
_Orchestrate your Docker container dependencies accordingly using `entrypoint: ["/wait-for-container.sh", "consul.${DOMAIN_NAME}"]`._

#### 12.1) Features
* **Service Discovery:** Acts as a centralized service catalog where microservices register themselves dynamically. When invoking an endpoint, Consul always provides a healthy, low-traffic service URL, seamlessly acting as an intelligent load balancer.
* **Java Spring Boot:** Integration works seamlessly with HashiCorp Consul and Spring Boot.
* **Health Checking:** Consul continuously monitors the health of registered services and nodes using custom probes, like checking Spring Boot Actuator endpoint or testing a TCP port. It removes the reference to the unhealthy service from its service registry and never provide the dead service url to clients.
* **Key/Value Store:** Consul includes a highly available, distributed Key/Value Store that acts as a central hub for dynamic application configurations. Tools like Spring Cloud Consul Config read these values at runtime, allowing you to update feature flags, API endpoints, or database connection strings across the cluster without restarting your containers.
* **Service Mesh:** Consul automatically establish secure, encrypted network connections between microservices using Mutual TLS (mTLS).
* **Remal Spring Box Integration:**
  * **Automated Service Registration:** Containers and microservices register themselves with Consul automatically upon startup. When an application in the Remal Box ecosystem needs to call a REST endpoint, it queries the cluster-wide Service Registry at runtime to get an active service URL. During each request, Consul returns a healthy, low-traffic instance URL.
  * **Service Discovery:** Applications running within the Remal Box ecosystem dynamically resolve REST endpoint URLs by querying the cluster-wide Service Registry at runtime. This eliminates the need for hardcoded network configurations and makes horizontal scaling of a service effortless.

    ![Grafana Data Sources](/assets/images/menu/virtualization/docker/spring-box/hashicorp-consul-services.png){: .centered-image }

  * **Dynamic Application Configuration:** Key/Value pairs defined in [config.properties](https://github.com/zappee/spring-box/blob/main/projects/springbox-welcome-service/src/main/resources/config.properties){: .src-link target="_blank" rel="noopener" } are automatically inserted into the Consul Key/Value Store during container startup, allowing the Spring Boot application to read them immediately.

    <div class="centered-image">
      <img src="/assets/images/menu/virtualization/docker/spring-box/hashicorp-consul-kv-store-1.png" alt="HashiCorp Consul K/V Store 1" style="width: 49%;" />
      <img src="/assets/images/menu/virtualization/docker/spring-box/hashicorp-consul-kv-store-2.png" alt="HashiCorp Consul K/V Store 2" style="width: 49%;" />
    </div>

Here is a typical `springbox-hashicorp-consul` container configuration:
```yaml
consul:
    image: springbox-hashicorp-consul:0.8.2
    container_name: consul.${DOMAIN_NAME}
    hostname: consul.${DOMAIN_NAME}
    entrypoint: ["/wait-for-container.sh", "pki.${DOMAIN_NAME}"]
    ports:
        - "13102:22"   # SSH
        - "13103:8501" # Consul web console, HTTPS
    environment:
        - PKI_HOST=pki.${DOMAIN_NAME}
    deploy:
        resources:
            limits:
                memory: 128M
    networks:
        - springbox-net
```

#### 12.2) Configuration highlights
* **Ports used by the container:**
  The parent image ports were covered previously. Listed below are the extra ports opened specifically by this layer.

  * **HTTPS API & Web UI port** (default: `8501`): The TLS-encrypted port used by applications (like Spring Boot) to read/write Key-Value pairs, register services, and serve the Consul Web UI.

* **Container environment variables:**
  These configuration keys are injected directly into the container's runtime environment, becoming active shell variables inside the container so that your application (such as Spring Boot) can seamlessly read them.

  Variables utilized by this image:
  * **CONSUL_CONFIG_DIR** (default: `/tmp/consul-config`): Directory path containing Consul's .json configuration files loaded at startup.
  * **CONSUL_DATA_DIR** (default: `/tmp/consul-data`): The directory path where Consul persists its runtime state, including Key/Value Store entries, registered services, and cluster metadata.

### 13) <span class="rect-space color-infra"></span> HashiCorp Vault Image
Image name: `springbox-vault`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/infrastructure/hcp-vault){: .src-link target="_blank" rel="noopener" }

Vault image is an extends of [Spring Box Base image](#7--the-spring-box-base-image) by adding a pre-installed, and ready-to-use HashiCorp Vault on top of that image.

HashiCorp Vault is an open-source, enterprise-grade identity-based secrets management platform.
It allows us to securely store, manage, and tightly control access to highly sensitive runtime tokens, passwords, certificates, encryption keys, and API credentials.

HashiCorp Consul and HashiCorp Vault solve completely different problems in a microservices architecture, though they are often used together.
Consul manages where services are and how they talk to each other, while Vault manages sensitive secrets and encryption.

**How They Work Together in the Spring Box / Spring Boot ecosystem:**
* **Use Consul for application Config & Routing:** Store your service URLs, Prometheus endpoints, logging levels, and feature flags in Consul so microservices can find each other and stay in sync.
* **Use Vault for Passwords & Certificates:** Never store database passwords, JWT signing keys, or private SSL keys in Consul's Key-Value store. Keep those in Vault so they are encrypted, audited, and rotated safely.
* **Vault can use Consul as Storage:** In production clusters, Vault actually uses Consul behind the scenes as its high-availability storage backend (so Vault's encrypted data stays replicated across nodes), while Consul relies on Vault to issue and rotate mTLS certificates for its service mesh.

#### 13.1) Features
* **Secure Secret Storage (Key-Value Store):** Vault encrypts sensitive data—such as API keys, database passwords, and environment variables before writing them to persistent storage. Even if an attacker gains access to the underlying storage disk or database, the data remains unreadable without Vault's master encryption key.
* **Dynamic Secrets:** Instead of storing long-lived, static passwords, Vault can generate temporary, on-demand credentials for databases (PostgreSQL, MySQL, MongoDB) or cloud providers (AWS, Azure, GCP). Each service gets unique credentials with a strict Time-to-Live (TTL), and Vault automatically revokes them when the lease expires.
* **Encryption as a Service (Transit Secrets Engine):** Vault allows applications to encrypt and decrypt data in transit and at rest via a simple REST API without exposing the raw encryption keys to the application developers or code. It also handles key rotation automatically.
* **PKI & Certificate Management:** Vault can act as an automated Certificate Authority (CA) as well, generating and renewing short-lived X.509 TLS/SSL certificates on the fly—eliminating manual certificate renewals and expired SSL outages.
* **Identity-Based Authentication & Fine-Grained Policies:** Before accessing any secret, a user or container must authenticate using trusted identity providers (such as Kubernetes service accounts, AppRole, LDAP, GitHub, or OIDC). Access is then restricted by strict ACL policies following the principle of least privilege.
* **Leasing, Renewal, and Revocation:** Every secret issued by Vault comes with a lease duration. Vault automatically revokes access when the lease ends, and administrators can immediately revoke single secrets or entire groups of credentials if a container or developer account is compromised.
* **Comprehensive Audit Logging:** Vault records a detailed, cryptographically signed audit log of every request and response—tracking who accessed which secret, from what IP address, and at what exact timestamp.

Here is a typical `springbox-vault` container configuration:
```yaml
vault:
    image: springbox-vault:0.8.2
    container_name: vault.${DOMAIN_NAME}
    hostname: vault.${DOMAIN_NAME}
    entrypoint: ["/wait-for-container.sh", "pki.${DOMAIN_NAME}"]
    ports:
        - "14012:22"   # SSH
        - "14016:8200" # vault client API port
    environment:
        - PKI_HOST=pki.${DOMAIN_NAME}
```

The following Docker Compose file provides a complete example of how to run HashiCorp Vault within the Spring Box environment:
* Docker Compose file: [compose.yml](https://github.com/zappee/spring-box/blob/main/docker/infrastructure/hcp-vault/compose.yml){: .src-link target="_blank" rel="noopener" }
* Environment file: [remal.com.env](https://github.com/zappee/spring-box/blob/main/docker/infrastructure/hcp-vault/remal.com.env){: .src-link target="_blank" rel="noopener" }

To start the complete environment, run:

```bash
docker compose --env-file=remal.com.env up
```

#### 13.2) Configuration highlights
* **Ports used by the container:**
  The parent image ports were covered previously. Listed below are the extra ports opened specifically by this layer.

  * **API & Web UI port** (default: `8200`): The primary port used by applications (like Spring Boot), the Vault CLI, and users accessing the Vault Web UI over HTTP or HTTPS.
  * **Cluster Communication port** (default: `8201`): Used for server-to-server cluster traffic, request forwarding from standby nodes to the active leader, and Raft integrated storage replication.

* **Container environment variables:**
  These configuration keys are injected directly into the container's runtime environment, becoming active shell variables inside the container so that your application (such as Spring Boot) can seamlessly read them.

  Variables utilized by this image:
  * **VAULT_CONFIG_FILE** (default: `/etc/vault.hcl`): Path to the main HashiCorp configuration file loaded by the Vault server at startup.
  * **VAULT_FILE_STORE** (default: `/opt/vault/data`): Directory path used by Vault's file storage backend to persist encrypted secrets, policies, and metadata. Mount a persistent volume here to prevent data loss across container restarts.
  * **VAULT_CLUSTER_NAME** (default: `springbox-vault-cluster`): Human-readable identifier assigned to the Vault cluster, visible in cluster status responses, metrics, and the Vault Web UI.
  * **VAULT_LOG_LEVEL** (default: `info`): Controls the verbosity of Vault's operational logs. Supported values include `trace`, `debug`, `info`, `warn`, and `err`.
  * **VAULT_INIT_LOG** (default: `/var/log/vault-tokens.txt`): File path where initial unseal keys and the root token are written when the Vault server is initialized for the first time. Secure or remove this file after storing the credentials safely.
  * **VAULT_LOG** (default: `/var/log/vault.log`): File path where Vault writes standard operational and server runtime logs.
  * **VAULT_AUDIT_LOG** (default: `/var/log/vault-audit.log`): File path where Vault's audit device records detailed logs of every incoming request and outgoing response for security auditing.

### 14) <span class="rect-space color-infra"></span> Hazelcast Cache Platform
Image name: `springbox-hazelcast`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/infrastructure/hazelcast-platform){: .src-link target="_blank" rel="noopener" }

This image is built on top of the [OpenJDK 21 Core Runtime image](#8--java-core-runtime-images) by adding a pre-installed, ready-to-use Hazelcast Platform.

Hazelcast Platform is an open-source, distributed in-memory computing and caching platform designed to deliver ultra-low-latency data access and real-time stream processing across clustered environments.
In microservices architectures like Spring Box, it acts as a fast, scalable data grid that reduces database load and keeps shared application state synchronized across nodes and applications especially when using horizontal scaling to run multiple instances of the same service.

#### 14.1) Features
* **Spring Boot Native Support:** Spring Boot integrates natively with Hazelcast and fully supports working with the cluster-wide cache infrastructure out of the box, without requiring any third-party dependencies.
* **Distributed In-Memory Data Grid (IMDG):** Hazelcast stores data in RAM across a cluster of nodes rather than on disk, providing microsecond-level read and write speeds while significantly reducing load on primary databases.
* **Flexible Deployment Topologies:** Supports Embedded-Cache, Client-Server, and Near-Cache.
  * **Embedded-Cache Topology:** Runs the Hazelcast node directly inside the Spring Boot application JVM, offering ultra-low-latency data access without extra network hops.
  * **Client-Server Cache Topology:** Separates the Hazelcast cluster from your Spring Boot applications, allowing the cache tier and microservices to scale independently while sharing cached data across Java applications.
  * **Near-Cache Topology:** Combines the Client-Server model with a local in-memory cache on the Spring Boot client side, delivering near-instant read performance for frequently accessed data.
* **Distributed Data Structures:** Offers familiar, thread-safe Java data structuresm such as `IMap`, `IQueue`, `ISet`, `IList`, `MultiMap`, and `Ringbuffer` that automatically partition and replicate data across cache cluster members.
* **High Availability & Data Partitioning:** Automatically splits data into partitions across Hazelcast Nodes and maintains configurable synchronous or asynchronous backups. If a Hazelcast server crashes, the cluster automatically rebalances partitions and recovers data without downtime.

Here is a typical multi-container configuration for a `springbox-hazelcast` cluster:
```yaml
hazelcast-1:
    image: springbox-hazelcast:0.8.2
    container_name: hazelcast-1.${DOMAIN_NAME}
    hostname: hazelcast-1.${DOMAIN_NAME}
    entrypoint: ["/wait-for-container.sh", "pki.${DOMAIN_NAME}"]
    ports:
        - "13062:22"   # SSH
        - "13063:5701" # Hazelcast client port
    environment:
        - PKI_HOST=pki.${DOMAIN_NAME}
        - HAZELCAST_CLUSTER_NAME=springbox-dev
    deploy:
        resources:
            limits:
                memory: 256M
    networks:
        - springbox-net

hazelcast-2:
    image: springbox-hazelcast:0.8.2
    container_name: hazelcast-2.${DOMAIN_NAME}
    hostname: hazelcast-2.${DOMAIN_NAME}
    entrypoint: ["/wait-for-container.sh", "pki.${DOMAIN_NAME}"]
    ports:
        - "13072:22"   # SSH
        - "13073:5701" # Hazelcast client port
    environment:
        - PKI_HOST=pki.${DOMAIN_NAME}
        - HAZELCAST_CLUSTER_NAME=springbox-dev
    deploy:
        resources:
            limits:
                memory: 256M
    networks:
        - springbox-net
```

This is how to configure a Java Runner container so that the Spring Boot application uses the Hazelcast cache grid:
```yaml
counter-service-1:
    image: springbox-openjdk-25-runner:0.8.2
    container_name: counter-service-1.${DOMAIN_NAME}
    hostname: counter-service-1.${DOMAIN_NAME}
    entrypoint: ["/wait-for-container.sh", "consul.${DOMAIN_NAME}"]
    ...
    environment:
        PKI_HOST: pki.${DOMAIN_NAME}
        CONSUL_SERVER_HOSTNAME: consul.${DOMAIN_NAME}
        HAZELCAST_CLUSTER_NAME: springbox-dev
        HAZELCAST_CLUSTER_MEMBERS: hazelcast-1.${DOMAIN_NAME}, hazelcast-2.${DOMAIN_NAME}
        JAVA_OPTS: ...
    deploy:
        resources:
            limits:
                memory: 256M
```

And the corresponding `application.properties` file to configure the Spring Boot application:

```properties
################################################################################
# Hazelcast Configuration
# Programmatic configuration is handled directly in Java code. The properties
# below serve as commented-out placeholders for environment-driven overrides.
################################################################################
#hazelcast.cluster.name=${HAZELCAST_CLUSTER_NAME}
#hazelcast.network.join.multicast.enabled=false
#hazelcast.network.join.tcp-ip.enabled=true
#hazelcast.network.join.tcp-ip.members=${HAZELCAST_CLUSTER_MEMBERS}
```

#### 14.2) Configuration highlights
* **Container environment variables:**
  These configuration keys are injected directly into the container's runtime environment, becoming active shell variables inside the container so that your application (such as Spring Boot) can seamlessly read them.

  Variables utilized by this image:
  * **HAZELCAST_HOME** (default: `/opt/hazelcast`): Path to the base directory where Hazelcast is installed, containing its binaries, startup scripts, and configuration files.
  * **HAZELCAST_CLUSTER_NAME** (default: `springbox-dev`): Unique name assigned to the Hazelcast cluster. Only nodes and Spring Boot clients configured with the exact same cluster name can discover each other and join the grid.
  * **HAZELCAST_CLUSTER_MEMBERS** (default: `NA`): Comma-separated list of hostnames or IP addresses (with optional ports, e.g., `hazelcast-1:5701,hazelcast-2:5701`) used for TCP/IP static cluster discovery. When left empty, the node starts as a standalone single-member cluster.

### 15) <span class="rect-space color-infra"></span> Private Certificate Authority (PKI) Server
Image name: `springbox-private-ca`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/infrastructure/easy-rsa-pki){: .src-link target="_blank" rel="noopener" }

This image is built on top of the [OpenJDK 17 Core Runtime image](#8--java-core-runtime-images) and includes a pre-installed, ready-to-use _Easy-RSA_ utility for managing Public Key Infrastructure (PKI).

[Easy-RSA](https://github.com/OpenVPN/easy-rsa){: target="_blank" rel="noopener" } is a lightweight, open-source command-line utility built on top of `OpenSSL` that simplifies the creation and management of a Public Key Infrastructure (PKI) and Certificate Authority (CA).
Instead of running complex, error-prone OpenSSL commands manually, Easy-RSA provides straightforward scripts to initialize a root CA, generate private keys, issue TLS/SSL certificates, and manage certificate revocations.

This component plays an important role in the Spring Box.
It acts as the internal trust store and manages the X.509 Public Key Infrastructure (PKI) used by infrastructure services, Spring Boot applications, and servers across the ecosystem.

#### 15.1) Features
* **Root Certificate Authority (CA) Creation:** Initializes a self-signed root CA (`ca.crt`) and secures its private key, establishing an internal trust anchor for your environment.
* **Key Pair & CSR Generation:** Automates the generation of private keys and Certificate Signing Requests (CSRs) for servers, microservices, and clients.
* **Certificate Signing & Issuance:** Signs incoming CSRs using our internal CA to produce valid X.509 server and client certificates (`server.crt`, `server.pem`) with configurable expiration periods.
* **Certificate Revocation Lists (CRLs):** Revokes compromised or retired certificates and generates updated CRL files so services know which certificates are no longer trusted.
* **Batch & Non-Interactive Automation:** Supports batch mode and environment variables to generate certificates automatically inside Docker containers and CI/CD pipelines without manual prompts.
* **Customizable Cryptographic Settings:** Lets you configure key algorithms (RSA or Elliptic Curve/EC), key sizes, digest algorithms (such as SHA-256), and Subject Alternative Names (SANs) via a central `vars` file or environment variables.
* **Cross-Platform & Lightweight:** Built as portable shell scripts on top of standard OpenSSL, running with minimal memory overhead in lightweight Linux containers.

Here is a typical Docker Compose configuration:
```yaml
pki:
    image: springbox-private-ca:0.8.2
    container_name: pki.${DOMAIN_NAME}
    hostname: pki.${DOMAIN_NAME}
    ports:
        - "12012:22"   # SSH
    environment:
        - EASYRSA_REQ_CN=${DOMAIN_NAME}
        - EASYRSA_REQ_COUNTRY=${EASYRSA_REQ_COUNTRY}
        - EASYRSA_REQ_PROVINCE=${EASYRSA_REQ_PROVINCE}
        - EASYRSA_REQ_CITY=${EASYRSA_REQ_CITY}
        - EASYRSA_REQ_ORG=${EASYRSA_REQ_ORG}
    deploy:
        resources:
            limits:
                memory: 64M
    networks:
        - springbox-net
```

Here is the content of the environment file used in the Docker Compose configuration:
```properties
# environment
DOMAIN_NAME=arnold.remal.com

# pki
EASYRSA_REQ_COUNTRY="DK"
EASYRSA_REQ_PROVINCE="Region Hovedstaden"
EASYRSA_REQ_CITY="Copenhagen"
EASYRSA_REQ_ORG="Remal Software"
```

#### 15.2) Configuration highlights
* **Automatic Root CA Self-Signed Certificate Generation:**
  During the container's very first boot, the root Certificate Authority (CA) is generated automatically.

  Issued files:
  * `ca.crt`: The public Root CA certificate distributed to services and clients so they can verify and trust certificates signed by this CA.
  * `ca.key`: The private key of the Root CA used to cryptographically sign server and client certificates. This file must remain strictly confidential inside the PKI container.

* **Remote Server Certificate Generation Script:**
  The `/opt/easy-rsa/generate-cert.sh` script included in this image allows any container in the Spring Box environment to request a TLS certificate on demand.

  This script expects three arguments:
  * Certificate type: Defines the role of the certificate. Supported values are `server`, `client`, or `serverClient`.
  * Hostname: The hostname of the requesting container, for example, `user-service-2.remal.com`.
  * SAN (Subject Alternative Name): Optional. Leave empty or provide a comma-separated list, for example, `DNS:user-service-2.remal.com,DNS:localhost,IP:127.0.0.1`.
  
  Once generated, the certificate files are immediately available to the requesting container.

  The following files are issued automatically:
  * `<hostname>.crt`: The public X.509 server certificate issued for the specific container hostname, signed by the Root CA.
  * `<hostname>.key`: The private key paired with `.crt`, used by the server to decrypt incoming TLS traffic and prove its identity.
  * `<hostname>.p12`: A PKCS#12 bundle that packages both the server certificate and its private key (along with the CA chain) into a single password-protected binary file, commonly used by Java and Spring Boot keystores.
  * `<hostname>.pem`: A Privacy-Enhanced Mail (Base64-encoded ASCII) certificate file containing the public certificate used by tools and services that expect PEM-formatted TLS credentials.

  Here is an example of a successful certificate generation log: [certificate-generation.log](/assets/docs/menu/virtualization/docker/spring-box/certificate-generation-log.txt){: .src-link target="_blank" rel="noopener" }

* **Safe certificate transfer between the containers:**
  Once the server certificates are issued they transferred to the requested Docker container using secure file copy (`scp`).

* **Container environment variables:**
  These configuration keys are injected directly into the container's runtime environment, becoming active shell variables inside the container so that your application (such as Spring Boot) can seamlessly read them.

  Variables utilized by this image:
  * **EASYRSA_HOME** (default: `/opt/easy-rsa`): Path to the base directory where Easy-RSA is installed, containing its scripts, configuration files, and generated PKI store.
  * **EASYRSA_REQ_CN** (default: `remal.com`): Common Name (CN) assigned to the Root Certificate Authority (CA), typically set to your internal domain name.
  * **EASYRSA_REQ_COUNTRY** (default: `HU`): Two-letter ISO country code embedded in the Root CA certificate's subject field.
  * **EASYRSA_REQ_PROVINCE** (default: `Central Hungary`): State or province name embedded in the Root CA certificate's subject field.
  * **EASYRSA_REQ_CITY** (default: `Budapest`): City or locality name embedded in the Root CA certificate's subject field.
  * **EASYRSA_REQ_ORG** (default: `Remal Software`): Organization or company name embedded in the Root CA certificate's subject field.
  * **EASYRSA_REQ_EMAIL** (default: `arnold.somogyi@gmail.com`): Administrator contact email address included in the Root CA certificate metadata.
  * **EASYRSA_REQ_OU** (default: `IT Department`): Organizational Unit (department or team name) embedded in the Root CA certificate's subject field.
  * **EASYRSA_ALGO** (default: `ec`): Cryptographic key algorithm used when generating key pairs. Common supported values are `ec` (Elliptic Curve) and `rsa`.
  * **EASYRSA_DIGEST** (default: `sha256`): Cryptographic hash algorithm used to sign certificates, for example, `sha256`, `sha384`, or `sha512`.
  * **EASYRSA_KEY_SIZE** (default: `2048`): Key length in bits used when `EASYRSA_ALGO` is set to `rsa` (ignored when using `ec`, which relies on elliptic curve parameters).
  * **EASYRSA_PASS** (default: `changeit`): Password used to encrypt the Root CA private key (`ca.key`) and protect exported PKCS#12 (`.p12`) certificate bundles.

### 16) <span class="rect-space color-infra"></span> Apache Tomcat 10 Image
Image name: `springbox-tomcat-10`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/infrastructure/tomcat-10){: .src-link target="_blank" rel="noopener" }

This image is built on top of the [OpenJDK 11 Core Runtime image](#8--java-core-runtime-images) and includes a pre-installed, pre-configured Apache Tomcat 10 server.

Apache Tomcat 10 is an open-source, lightweight Java servlet container and HTTP web server.
In the _Spring Box_ ecosystem, it serves as a dedicated runtime environment for hosting and serving Java web archives (`.war`) and web-based applications over HTTP and HTTPS.

#### 16.1) Features
* **Non-Blocking I/O:** Uses asynchronous, non-blocking network connectors to handle thousands of concurrent HTTP requests and REST API calls with minimal thread overhead.
* **HTTP/2 & WebSocket Support:** Supports multiplexed, low-latency HTTP/2 streams for faster Angular/React frontend loading alongside native WebSocket support for real-time communication.
* **Static Asset & SPA Hosting:** Efficiently serves compiled frontend bundles (Angular, React, Vue) directly from disk with built-in Gzip/Brotli compression, caching headers, and custom rewrite rules for client-side routing.
* **Virtual Threads Support:** Supports Java Virtual Threads on modern JVMs (Java 21+), enabling high-throughput microservices without complex reactive programming.
* **Built-In TLS/SSL & OpenSSL Integration:** Provides native HTTPS termination using standard Java keystores (.p12) or PEM certificates (.crt, .key), with optional native OpenSSL acceleration.
* **Lightweight & Container-Optimized:** Starts up rapidly with low memory consumption and simple XML driven configuration, making it ideal for Docker containers and horizontal scaling.
* **Remal Spring Box Integration:**
  * **Pre-Configured Administrator User:** Includes a pre-configured user account with remote administrative access to both the `host-manager` and `manager` web applications.

Here is a typical Docker Compose configuration:
```yaml
tomcat:
  image: springbox-tomcat-10:0.8.2
  container_name: tomcat.${DOMAIN_NAME}
  hostname: tomcat.${DOMAIN_NAME}
  ports:
    - "13302:22"   # SSH
    - "13303:8080" # HTTP
    - "13304:8443" # HTTPS
  deploy:
    resources:
      limits:
        memory: 512M
  networks:
    - springbox-net
```

#### 16.2) Configuration highlights
* **Container environment variables:**
  These configuration keys are injected directly into the container's runtime environment, becoming active shell variables inside the container so that your application (such as Spring Boot) can seamlessly read them.

  Variables utilized by this image:
  * **CATALINA_HOME** (default: `/opt/tomcat`): Path to the root installation directory of Apache Tomcat, containing its binaries, configuration files, logs, and web application deployment folder (`webapps/`).
  * **CATALINA_USER** (default: `admin`): Username created at container startup with administrative privileges to access the Tomcat `manager` and `host-manager` web interfaces.
  * **CATALINA_PASSWORD** (default: `password`): Password assigned to the administrator account.
  * **JAVA_OPTIONS**: JVM startup arguments passed to the Tomcat to configure initial/maximum heap memory, garbage collection behavior, and logging properties.

### 17) <span class="rect-space color-monitor"></span> Prometheus Time-Series Database Server
Image name: `springbox-prometheus`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/monitoring/prometheus){: .src-link target="_blank" rel="noopener" }

This image is built on top of the [Spring Box Base image](#7--the-spring-box-base-image) and adds a pre-installed, ready-to-use Prometheus server.

Prometheus is a leading open-source monitoring and alerting toolkit for applications, infrastructure, and services maintained by the Cloud Native Computing Foundation (CNCF).
It collects and stores real-time numeric metrics from servers, containers, and applications as time-series data storing them in a high-performance time-series database.
With built-in service discovery and a flexible query language, Prometheus helps engineering teams track system health, analyze performance trends, and catch issues before they impact users.

Prometheus plays an important role in the Spring Boot ecosystem, helping teams monitor service availability and performance, identify performance bottlenecks, and diagnose system-wide issues.

#### 17.1) Features
* **Time-series metrics:** Records timestamped measurements to help track system and application performance over time.
* **Multi-Dimensional Data Model:** Metrics are identified by a name and custom Key/Value pairs called labels, allowing to slice, filter, and aggregate performance data by service, instance, or environment. Spring Box metrics can be found under the `remal*` prefix.
* **PromQL Query Language:** The built Prometheus Query Language (PromQL) lets you analyze real-time data, calculate rates, and generate custom insights for dashboards or alerts.
* **Automated Pull-Based metric collection:** Prometheus periodically scrapes metrics from configured HTTP endpoints and automatically discovers dynamic targets in environments like Kubernetes and major cloud providers.
* **Rules and alerting:** Define custom alert rules in PromQL and route notifications to Slack, email, or PagerDuty through the Alertmanager component.
* **Service discovery:** Finds monitoring targets automatically or uses static configuration. • In the Spring Boot ecosystem, Prometheus integrates with HashiCorp Consul to effortlessly monitor Java applications running inside [Java Runner](#9--java-runner-images) containers.
* **Visualization support:** Works with dashboards and graphing tools to help teams explore metrics.
* **Java Spring Boot:** Prometheus integrates seamlessly with Spring Boot using _Spring Boot Actuator_ and the _Micrometer_ library.
* **Secured Communication:** Integration with the [Private Certificate Authority (PKI)](#15--private-certificate-authority-pki-server) ensures that all communication channels between Prometheus and Java applications use encrypted HTTPS connections.
* **Remal Spring Box Integration:** Prometheus automatically scrapes metrics from all Docker containers, services, and hosts registered in the *Spring Box Service Registry*, letting you monitor Spring Boot applications out of the box with zero extra code. Note that the scrape interval is set to an aggressive `1s` for responsive local testing in the [prometheus.yml](https://github.com/zappee/spring-box/blob/main/docker/monitoring/prometheus/config/prometheus.yml){: .src-link target="_blank" rel="noopener" }, we recommend increasing this to `15s` in production to avoid high CPU overhead.

Here is a typical Docker Compose configuration:
```yaml
prometheus:
  image: springbox-prometheus:0.8.2
  container_name: prometheus.${DOMAIN_NAME}
  hostname: prometheus.${DOMAIN_NAME}
  entrypoint: ["/wait-for-container.sh", "consul.${DOMAIN_NAME}"]
  ports:
    - "13082:22"   # SSH
    - "13083:9090" # HTTPS Web console
  environment:
    - PKI_HOST=pki.${DOMAIN_NAME}
    - CONSUL_HOST=consul.${DOMAIN_NAME}
  deploy:
    resources:
      limits:
        memory: 128M
  networks:
    - springbox-net
```

The chart on the left below shows the total number of REST calls over a one-minute time frame within the Spring Box Demo environment, while the chart on the right breaks down the total REST calls by Docker container (instance).

<div class="centered-image">
  <img src="/assets/images/menu/virtualization/docker/spring-box/prometheus_round+sum+increase_method_calls-total.png" alt="Prometheus chart" style="width: 49%;" />
  <img src="/assets/images/menu/virtualization/docker/spring-box/prometheus_round+sum-by-instance+instance-increase_method-calls-total.png" alt="Prometheus chart" style="width: 49%;" />
</div>

All network traffic behind these charts comes from the [traffic generator script](https://github.com/zappee/spring-box/blob/65-update-readme/projects/bin/traffic-generator.sh){: .src-link target="_blank" rel="noopener" }.
For details on setting up the underlying Docker environment, see [Running the Spring Boot Demo](#20-running-the-spring-boot-demo).

#### 17.2) Configuration highlights
* **Container environment variables:**
  These configuration keys are injected directly into the container's runtime environment, becoming active shell variables inside the container so that your application (such as Spring Boot) can seamlessly read them.

  Variables utilized by this image:
  * **PROMETHEUS_HOME** (default: `/opt/prometheus`): The base installation directory containing the server binaries, configuration files, and runtime assets.
  * **PROMETHEUS_CONFIG** (default: `/opt/prometheus/prometheus.yml`): Path to the main Prometheus configuration file that defines scrape targets, intervals, and alerting rules.
  * **PROMETHEUS_WEB_CONFIG** (default: `/opt/prometheus/web-config.yml`): Path to the web configuration file used to enable TLS/HTTPS encryption and basic authentication for the web UI and API.
  * **PROMETHEUS_LOG** (default: `/var/log/prometheus.log`): File path where standard runtime and error logs are written.
  * **PROMETHEUS_STORAGE** (default: `/opt/prometheus/data`): Directory path for Prometheus's local Time Series Database (TSDB) where scraped metrics data is persisted.

### 18) <span class="rect-space color-monitor"></span> Grafana
Image name: `springbox-grafana`
{: .docker-link }

[Source Code](https://github.com/zappee/spring-box/tree/main/docker/monitoring/grafana){: .src-link target="_blank" rel="noopener" }

This image is built on top of the [Spring Box Base image](#7--the-spring-box-base-image) and adds a pre-installed, ready-to-use Grafana platform.

Grafana is an open-source analytics and interactive visualization platform used to monitor applications, infrastructure, and microservices in real time.
It connects directly to a wide range of data sources — such as Prometheus, InfluxDB, Elasticsearch, and SQL databases — without requiring you to migrate your data first.
Through customizable dashboards, charts, and alerts, it helps teams track system performance, diagnose bottlenecks, and understand real-time metrics at a glance.

In Spring Box, Grafana acts as the visual monitoring layer, giving you instant insight into live REST traffic, service performance, JVM and container health, and service activity.

#### 18.1) Features
* **Multi-Source Integration:** Connects natively to dozens of data sources - including Prometheus, Loki, Elasticsearch, InfluxDB, and SQL databases - allowing you to combine metrics, logs, and traces in one place.
* **Interactive Dashboards:** Offers rich visualization panels (time-series graphs, gauges, heatmaps, tables, and stat cards) with dynamic time-range filtering and drill-down views.
* **Visual Query Builder (PromQL):** Includes an interactive query editor with autocomplete and syntax highlighting to build and test Prometheus queries on the fly.
* **Unified Alerting:** Allows you to define threshold-based alert rules directly on panels and route notifications to Slack, email, PagerDuty, or webhooks.
* **Remal Spring Box Integration:**
  * **Pre-configured Dashboard & Data Source:** Within the Spring Box ecosystem, Grafana automatically connects to Prometheus through a pre-configured data source. It also ships with a built-in dashboard designed for visualizing *Spring Box Demo* metrics. By default, the dashboard refresh interval is set to `1s` for real-time local observation, though we recommend changing it to `15s` in production environments.

    ![Grafana data sources](/assets/images/menu/virtualization/docker/spring-box/grafana-datasources.png){: .centered-image }

  * **Default Credentials:** The default login credentials are `admin` / `password`.
  * **Ready-to-Use Image Renderer:** While Grafana does not include image rendering out of the box, Spring Box comes with the Grafana Image Renderer pre-configured and ready to convert dashboards and panels into static PNG snapshots for alerts and sharing. [View sample PNG]({{ '/assets/images/menu/virtualization/docker/spring-box/grafana-remal-box-dashboard-screenshot.png' | relative_url }}){: .src-link target="_blank" rel="noopener noreferrer" }

    <video autoplay loop muted playsinline width="100%">
      <source src="{{ '/assets/videos/menu/virtualization/docker/spring-box/grafana-dashboard-demo.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support the video tag.
    </video>

    All network traffic behind these charts comes from the [traffic generator script](https://github.com/zappee/spring-box/blob/65-update-readme/projects/bin/traffic-generator.sh){: .src-link target="_blank" rel="noopener" }.
    For details on setting up the underlying Docker environment, see [Running the Spring Boot Demo](#20-running-the-spring-boot-demo).

Here is a typical Docker Compose configuration:
```yaml
grafana:
    image: springbox-grafana:0.8.2
    container_name: grafana.${DOMAIN_NAME}
    hostname: grafana.${DOMAIN_NAME}
    entrypoint: ["/wait-for-container.sh", "consul.${DOMAIN_NAME}"]
    ports:
        - "13082:22"   # SSH
        - "13083:3000" # HTTPS
    environment:
        - PKI_HOST=pki.${DOMAIN_NAME}
        - PROMETHEUS_HOST=prometheus.${DOMAIN_NAME}
        - GRAFANA_USER=admin
        - GRAFANA_PASSWORD=password
    networks:
        - springbox-net
```

#### 18.2) Configuration highlights
* **Container environment variables:**
  These configuration keys are injected directly into the container's runtime environment, becoming active shell variables inside the container so that your application (such as Spring Boot) can seamlessly read them.

  Variables utilized by this image:
  * **PROMETHEUS_HOST** (default: `prometheus.remal.com`): Hostname or domain name of the Prometheus server used for data source configuration.
  * **PROMETHEUS_PORT** (default: `9090`): Network port on which the Prometheus server listens.
  * **PROMETHEUS_PROTOCOL** (default: `https`): Protocol (`http` or `https`) used to connect to the Prometheus.
  * **GRAFANA_PROTOCOL** (default: `https`): Protocol (`http` or `https`) used by the Grafana web server.
  * **GRAFANA_PORT** (default: `3000`): Network port exposed by the Grafana web interface and API.
  * **GRAFANA_USER** (default: `admin`): Default administrator username created on initial startup.
  * **GRAFANA_PASSWORD** (default: `password`): Default administrator password created on initial startup.
  * **GRAFANA_HOME** (default: `/opt/grafana`): Base installation directory containing the server binaries, static assets, and runtime files.
  * **GRAFANA_CUSTOM_CONFIG** (default: `${GRAFANA_HOME}/conf/custom.ini`): Path to the custom configuration file used to override default server settings.
  * **GRAFANA_PROVISIONING_DIR** (default: `${GRAFANA_HOME}/conf/provisioning`): Directory containing YAML provisioning files for automatically configuring data sources and dashboards at startup.
  * **GRAFANA_STORAGE_DIR** (default: `${GRAFANA_HOME}/data`): Directory where the embedded SQLite database, sessions, and persistent runtime data are stored.
  * **GRAFANA_PLUGINS_DIR** (default: `${GRAFANA_HOME}/data/plugins`): Directory where installed plugins are stored and loaded from.
  * **GRAFANA_DASHBOARDS_DIR** (default: `${GRAFANA_HOME}/dashboards`): Directory holding the pre-built JSON dashboard definitions loaded at startup.
  * **GRAFANA_LOG_DIR** (default: `/var/log/grafana`): Directory where server runtime and error logs are written.
  * **GRAFANA_IMAGE_RENDERER_BIN** (default: `grafana-image-renderer-linux-amd64-5.12.11`): Filename of the standalone image renderer binary used to capture panels as PNG snapshots.
  * **GRAFANA_IMAGE_RENDERER_PORT** (default: `8081`): Internal port on which the image renderer service listens for snapshot requests.
  * **GRAFANA_IMAGE_RENDERER_TOKEN** (default: `secret-render-token`): Shared authentication token used to secure communication between Grafana and the image renderer service.

### 19) How to build the Docker images

#### 19.1) Get the source code
```bash
git clone https://github.com/zappee/spring-box.git
```

#### 19.2) Downloads installation archives
Spring Box Docker images come pre-installed with server software built directly from official release packages.
During the build process, these packages are unpacked to install the required tools and servers from official sources.
To complete this setup, you will need the official release packages.

You can download them individually from the respective product pages, or access all of them in one place via [this shared drive](https://drive.google.com/drive/u/0/folders/1RUkp1vwSX0aTdlQ2zgyOUKQexHovHY77){: .src-link target="_blank" rel="noopener" }.

![Remal Spring Box nstallation archives](/assets/images/menu/virtualization/docker/spring-box/remal-springbox-installation-archives.png){: .centered-image }

#### 19.3) Build the Images
To keep image sizes under control, you can build Spring Box images in two different ways:
* **fat:**
  Best for quick local builds where image size is not a concern.
  During the build, installation archives (such as `prometheus-linux.tar.gz`) are copied into the container via Docker's `COPY` command, unpacked, installed, and then deleted.
  However, because Docker layers are immutable, deleting a file in a later step does not reclaim space from the earlier `COPY` layer, resulting in a larger final image.
* **slim (default):**
  Recommended for production to save disk space and reduce cloud storage or bandwidth costs.
  Instead of copying local archives into the image, the build process uses `wget` to download the required installation packages on the fly from a local web server, unpacks them, and removes the archives within the same Docker `RUN` layer.
  This prevents installation files from being persisted in any layer, keeping the final image as small as possible.

**Steps**
1. Download [Apache Tomcat from here](https://tomcat.apache.org/download-10.cgi){: target="_blank" rel="noopener" } and start it on your machine:

   ```bash
   cd /path/to/tomcat/bin
   ./catalina.sh run
   ```
2. Copy the downloaded packages under the Tomcat's `webapps/docker-build` folder:

   ```bash
   └── tomcat
       └── webapps 
           └── docker-build
               ├── apache-tomcat-10.1.61.tar.gz
               ├── consul_2.1.0_linux_386.zip
               ├── EasyRSA-3.2.7.tgz
               ├── grafana-enterprise_13.3.0_40412481033_linux_amd64.tar.gz
               ├── grafana-image-renderer-linux-amd64-5.12.11
               ├── hazelcast-5.7.0-slim.tar.gz
               ├── prometheus-3.16.0.linux-amd64.tar.gz
               └── vault_2.2.1_linux_386.zip
   ```
   Once you have started the Tomcat server and copied the files to the correct directory, verify your setup by downloading one of the archives from the following URL: [http://localhost:8080/docker-build/consul_2.1.0_linux_386.zip](http://localhost:8080/docker-build/consul_2.1.0_linux_386.zip){: .src-link target="_blank" rel="noopener" }.
3. As mentioned earlier, the `fat` build type relies on installation archives.
   Because these files are very large and exceed GitHub's default file size limits, they are not pushed to the repository.
   Instead, the Spring Box project uses zero-length placeholder files inside the `bin/` directories to indicate where each archive belongs.
   
   Before building the Spring Box Docker images, you must replace the zero-byte placeholder files in the project with the actual installation archives.
   The [update-binaries.sh](https://github.com/zappee/spring-box/blob/main/update-binaries.sh){: .src-link target="_blank" rel="noopener" } script automates this process by copying each installation package to its target directory.

   1. Open `update-binaries.sh` and update the following variables to match your local setup:
      * **REMAL_BINARY_HOME:** The path to the directory inside Tomcat's `webapps` folder where the installation archives are stored, for example, `$TOMCAT_HOME/webapps/docker-build`.
      * **PROJECT_HOME:** The path to the local directory where you cloned the [Remal Spring Box repository](https://github.com/zappee/spring-box), for example, `$HOME/Java/spring-box`.

   2. Run the script in restore mode to copy the installation archives into the project directories:

      ```bash
      ./update-binaries.sh 1
      ```
4. Build the Docker images using

   ```bash
   ./sb.sh abcde
   ```
5. Ready-to-Use Docker Images

   | IMAGE | DISK USAGE | CONTENT SIZE |
   | :--- | ---: | ---: |
   | `springbox-base:0.8.2` | 35.6MB | 10.6MB |
   | `springbox-grafana:0.8.2` | 3.42GB | 906MB |
   | `springbox-hashicorp-consul:0.8.2` | 838MB | 263MB |
   | `springbox-hashicorp-vault:0.8.2` | 762MB | 202MB |
   | `springbox-hazelcast:0.8.2` | 615MB | 220MB |
   | `springbox-openjdk-11:0.8.2` | 443MB | 151MB |
   | `springbox-openjdk-17:0.8.2` | 477MB | 160MB |
   | `springbox-openjdk-21-omni-runner:0.8.2` | 597MB | 200MB |
   | `springbox-openjdk-21-postgres-runner:0.8.2` | 572MB | 191MB |
   | `springbox-openjdk-21-runner:0.8.2` | 516MB | 174MB |
   | `springbox-openjdk-21:0.8.2` | 516MB | 174MB |
   | `springbox-openjdk-25-postgres-runner:0.8.2` | 636MB | 210MB |
   | `springbox-openjdk-25-runner:0.8.2` | 581MB | 193MB |
   | `springbox-openjdk-25:0.8.2`  | 581MB | 193MB |
   | `springbox-private-ca:0.8.2` | 477MB | 161MB |
   | `springbox-prometheus:0.8.2` | 420MB | 126MB |
   | `springbox-tomcat-10:0.8.2` | 473MB | 165MB |

💡 _**Note:**_
_The project's main build script is [sb.sh](https://github.com/zappee/spring-box/blob/main/sb.sh){: .src-link target="_blank" rel="noopener" }._
_Running this script without parameters displays all supported commands._
_For example, run `./sb.sh y` to remove all Docker volumes, or `./sb.sh wxy` to remove all Remal Docker containers, images, and volumes._

### 20) Running the Spring Boot Demo
[Link to the source code](https://github.com/zappee/spring-box/tree/main/projects){: .src-link target="_blank" rel="noopener" }

The Spring Box Demo is a collection of REST services that demonstrates:
* RREST endpoint registration with the service registry
* Service lookup
* Kafka producers and consumers
* Kafka message browser
* Cluster-safe counter backed by Hazelcast cache
* Central configuration using Consul Key/Value Store
* Database-per-Service design pattern implementation

**Steps**
1. **Build the Java project with Maven**

   ```bash
   cd projects/
   mvn clean packages
   ```

2. **Configure Docker volumes**

   The runnable Spring Boot `.jar` files are mounted into the *Spring Box Runner* containers via Docker `volumes`.
   Before starting the Remal Box Demo environment, set the path to the `.jar` files by updating the `PROJECT_HOME` variable in [remal.com.env](https://github.com/zappee/spring-box/blob/main/projects/remal.com.env){: .src-link target="_blank" rel="noopener" }.

3. **Start the demo stack**

   ```bash
   ./sb.sh s
   ```
4. **Clean up your workspace**
   * Delete Remal Docker images: `./sb.sh x`
   * Delete all Remal images, stopped Remal containers, and used Docker volumes in one shot: `./sb.sh wxy`

### 21) 🤝 Contributing

{% include buy-me-a-coffee-button.md %}

Whether it's a 💡 new feature, an ⚡ optimization, or a 🐛 bug report, your input makes this project better.

Feel free to [open an issue](https://github.com/zappee/spring-box/issues){: target="_blank" rel="noopener" } or submit a pull request anytime!

**Contributions and pull requests are always welcome! 🚀**

---

### Appendix 1) How to Horizontally Scale Java Runner Containers

Imagine you are building an application using a microservice architecture where each service persists its own data, for example, a *Customer Service* storing customer profiles and an *Order Service* storing orders.

**Problem**

Suppose the *Customer Service* faces high traffic, so you spin up 5 instances.
Each instance has its own separate database, and all REST endpoints sit behind a load balancer (or service registry).

1. A client sends a request to create a new customer.
2. The request routes to **instance 3/5**, which persists the customer in its local database.
3. Immediately after, the same client sends a `GET` request to confirm the creation and view the customer's details.
4. This second request routes to **instance 1/5**, which does not have that customer in its database yet.

**Challenges**
* **Data synchronization:** How do you ensure instance `1/5` syncs the newly created customer from instance `3/5`'s database?
* **Cold-start initialization:** How do you populate the empty database of a brand-new service instance when it first spins up?
* **Primary key collisions:** How do you keep primary keys (`PK`) in sync across separate databases—especially after errors and rollbacks, if you rely on database sequences?
* **Read/write separation:** How do you cleanly decouple read (`GET`) operations from write (`INSERT`/`UPDATE`) operations?

**Solution**
* **Database-per-Service** design pattern.
* **Command Query Responsibility Segregation (CQRS) design pattern:** Decouples read (`GET`) and write (`POST`/`PUT`/`DELETE`) workloads so each can scale independently:
  * **Reads (Query side):** `GET` requests are routed through the Service Registry (Consul) and served directly from any service instance's local database for fast, low-latency lookups.
  * **Writes (Command side):** Write operations are published as events to a **Kafka topic** rather than written to a single instance's database directly. Every service instance consumes from the topic to update its own database, ensuring durable persistence, reliable error handling and retries, and automatic state synchronization across all instances (including newly started ones).
* **Distributed unique ID generation** using URL-friendly **Nano IDs** instead of database sequences.
* **Cold-start initialization (New instances):** When a new service instance starts up with an empty database, it reads the historical event stream from the beginning of the Kafka topic (`auto.offset.reset=earliest`) to replay and populate its initial data, bringing its database state completely in sync with all other running instances before serving traffic.

  ![How to Horizontally Scale Java Runner Containers](/assets/images/menu/virtualization/docker/spring-box/remal-springbox-scale-runner-containers.png){: .centered-image }
