# Stage 1: Build MailHog from source
FROM golang:1.18-alpine AS builder

# Enable legacy GOPATH mode
ENV GO111MODULE=off

# Set the expected Go import path
WORKDIR /go/src/github.com/mailhog/MailHog

# Copy application source and vendored dependencies
COPY . .

# Compile MailHog using local vendored dependencies
RUN go build -o /mailhog .

# Stage 2: Runtime image
FROM alpine:3.19

# Create a non-root user
RUN adduser -D -u 1000 mailhog

# Copy compiled executable
COPY --from=builder /mailhog /usr/local/bin/MailHog

# Switch to non-root user
USER mailhog

WORKDIR /home/mailhog

# SMTP and HTTP ports
EXPOSE 1025 8025

# Start MailHog
ENTRYPOINT ["MailHog"]
