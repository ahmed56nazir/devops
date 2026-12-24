# Task 1: Dockerizing MailHog Application

## 1. Introduction

This task demonstrates the containerization of the MailHog application using Docker.

MailHog is an email testing tool that acts as a local SMTP server. It captures emails sent by applications and displays them through a web-based interface instead of delivering them to real email recipients.

The application was built from its source code using a custom multi-stage Dockerfile.

## 2. Technologies Used

- Docker Engine
- Docker Images
- Docker Containers
- Go (Golang)
- Alpine Linux
- Python SMTP Library
- MailHog

## 3. Project Structure

```text
task1/
├── MailHog/
│   ├── Dockerfile
│   ├── Dockerfile.original
│   ├── README.md
│   ├── main.go
│   ├── vendor/
│   └── ...
├── screenshots/
│   ├── 01_Dockerfile_Configuration.png
│   ├── 02_Docker_Image_Build.png
│   ├── 03_Docker_Container_Running.png
│   ├── 04_MailHog_Web_Interface.png
│   └── 05_SMTP_Email_Test.png
└── README.md
```

## 4. Dockerfile Configuration

A multi-stage Dockerfile was created to build the MailHog application.

The first stage uses the Go 1.18 Alpine image to compile the application from source code. The second stage uses Alpine Linux as a lightweight runtime environment.

The container runs using a non-root user.

## 5. Building the Docker Image

The following command was used to build the custom Docker image:

```bash
docker build -t mailhog-custom:v1 .
```

The image was successfully created with the tag `mailhog-custom:v1`.

## 6. Running the Docker Container

The following command was used to create and start the container:

```bash
docker run -dp 127.0.0.1:1025:1025 -p 127.0.0.1:8025:8025 --name mailhog mailhog-custom:v1
```

### Port Mapping

| Port | Purpose |
|---|---|
| 1025 | SMTP server |
| 8025 | Web interface |

## 7. Container Verification

The following command was used to verify the running container:

```bash
docker ps
```

Container logs were checked using:

```bash
docker logs mailhog
```

The logs confirmed that the SMTP server and HTTP web interface started successfully.

## 8. Application Testing

The MailHog web interface was accessed through:

```text
http://localhost:8025
```

A test email was sent using Python's built-in SMTP library (`smtplib`) through port 1025.

The email was successfully captured and displayed in the MailHog inbox.

This verified that the SMTP service and web interface were functioning correctly.

## 9. Screenshots

The `screenshots` directory contains the following evidence:

1. Dockerfile configuration.
2. Docker image build.
3. Running Docker container.
4. MailHog web interface.
5. SMTP email testing.

## 10. Conclusion

The MailHog application was successfully containerized using a custom multi-stage Dockerfile.

A Docker image was built, a container was launched, and both the SMTP service and web interface were tested successfully.

The application is now ready for the subsequent Docker Hub and Kubernetes deployment tasks.
