# Backend (Node.js)

The backend follows a layered architecture:

routes → controllers → services → database

## Folder structure

backend/
├── routes/        # HTTP routing only
├── controllers/   # Request orchestration
├── services/      # Business logic
├── db/            # SQLite access
├── middlewares/   # Error handling
└── server.js      # Application entry point

# Each layer
- Routes: define endpoints and middleware
- Controllers: validate input and orchestrate services
- Services: contain all business logic
- Database: isolated SQLite access
