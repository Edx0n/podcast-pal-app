# Podcast Pal

![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3-6db33f?logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.9-c71a36?logo=apachemaven&logoColor=white)

## Overview
A robust backend for tracking podcast listening habits, episode progress, and insightful analytics.

## Features
- Manage podcast subscriptions
- Track episode listening progress
- Log starred clips with timestamps
- Analytics: Weekly listening minutes and subscription-to-listened ratio

## Tech Stack
- Java 21
- Spring Boot 3.4
- Maven

## Getting Started
### Prerequisites
- JDK 21
- Maven 3.9+

### Installation
```bash
cd backend
./mvnw clean install
```

### Run
```bash
./mvnw spring-boot:run
```

## Project Structure
```
src/main/java/dev/edx0n/podcastpal/
├── controller/  # REST Endpoints
├── dto/         # Request/Response Records
├── model/       # Domain Entities
├── service/     # Business Logic
└── store/       # In-memory Repository
```

## Available Scripts
- `./mvnw spring-boot:run` — Start the application
- `./mvnw test` — Run unit tests

## License
MIT

## Author
Built by [@Edx0n](https://github.com/Edx0n)