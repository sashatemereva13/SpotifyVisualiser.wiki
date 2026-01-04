# Architecture Overview

The project follows a service-oriented architecture with clear separation
of responsibilities.

## High-level components

- **Frontend**
  - Sends audio files
  - Requests analysis results
  - Displays visualizations

- **Node.js Backend**
  - Handles uploads
  - Stores metadata in SQLite
  - Orchestrates analysis requests
  - Exposes REST API

- **Python Analysis Service**
  - Performs audio feature extraction
  - Uses librosa and numpy
  - Exposes HTTP endpoint

## Data flow

1. User uploads an audio file
2. Backend stores file + metadata
3. Backend calls Python service with file path
4. Python service analyzes audio and returns JSON
5. Backend stores and exposes results


## Each layer
- Routes: define endpoints and middleware
- Controllers: validate input and orchestrate services
- Services: contain all business logic
- Database: isolated SQLite access
