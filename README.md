DevOps Intern Stage 2 - Blue/Green Nginx Failover

This project implements a Blue/Green deployment with automatic failover using Nginx and Docker Compose.

Prerequisites

Docker

Docker Compose

How to Run

Clone the repository

Create .env file:

cp .env.example .env


Edit .env:
Update BLUE_IMAGE and GREEN_IMAGE with the correct image URLs provided in the task. You can also change RELEASE_IDs or the ACTIVE_POOL (set to blue by default).

Start the services:

docker-compose up -d


(Note: The task does not require a build step, so -d is sufficient. You can add --build if you prefer.)

How to Test

1. Test Baseline (Blue Active)

All requests should go to the blue pool.

curl -i http://localhost:8080/version


Expected Output:

HTTP/1.1 200 OK
...
X-App-Pool: blue
X-Release-Id: release-1.0.0-blue
...


2. Induce Downtime on Blue

We call the Blue app directly on its exposed port (8081) to trigger its chaos mode.

curl -X POST http://localhost:8081/chaos/start?mode=error


3. Test Automatic Failover (Zero Downtime)

Immediately query the Nginx proxy. Nginx should detect the failure from Blue, retry the request on Green, and return a 200 OK without the client ever seeing an error.

curl -i http://localhost:8080/version


Expected Output (Immediate):

HTTP/1.1 200 OK
...
X-App-Pool: green
X-Release-Id: release-1.0.0-green
...


All subsequent requests will also go to Green until Blue recovers and the fail_timeout (5s) expires.

4. Stop Chaos (Optional)

You can stop the chaos mode on Blue to test failback.

curl -X POST http://localhost:8081/chaos/stop


After 5 seconds (the fail_timeout), Nginx will resume sending traffic to Blue.