# Campus Tasks API - Age Calculator

A simple Node.js web application built for OS Lab Assignment #2. It calculates a user's age based on their birth year.

## Tech Stack

- Node.jscc
- Docker
- Docker Compose

## How to Build and Run using Docker

1. Clone this repository.
2. Run: docker-compose up -d --build
3. Open your browser and go to: http://localhost:8080

## How to Stop

Run: docker-compose down
## Production Deployment (AWS EC2)
- **Production URL:** http://13.53.133.97:8080
- **Cloud Provider:** AWS EC2 (Ubuntu 24.04 LTS, t3.micro)

### Deployment Steps
1. Connected to the AWS EC2 instance via EC2 Instance Connect.
2. Installed Git, Docker, and Docker Compose v2 (`sudo apt install -y git docker.io docker-compose-v2`).
3. Cloned the repository: `git clone https://github.com/tariqalghalban98/Campus_Tasks_API.git`
4. Built and started the container in detached mode: `sudo docker compose up -d --build`
5. Verified the running container on port `8080` using `sudo docker ps` and configured AWS Security Group inbound rules for port `8080`.
