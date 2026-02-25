# Prode Oeste

## Project Overview
Prode Oeste is a sports prediction platform designed for local communities. The core focus of this application is delivering a seamless user experience during high-traffic events while strictly preserving competition integrity. To achieve this, all point calculation logic and result processing are centralized on the server. This design ensures that scores remain entirely accurate, logically sound, and completely immune to client-side manipulation.

## Core Business & Design Decisions

### The MEVN Stack
The platform is built on the MEVN stack (MongoDB, Express.js, Vue.js, Node.js):
- **Reactive UI:** Vue.js is leveraged on the frontend to provide a highly reactive interface, allowing for seamless state updates and a fluid experience when navigating between matches and rankings.
- **Fast Iteration:** Using Node.js and Express for the backend enables rapid feature iteration in a single language ecosystem (JavaScript) and allows the server to efficiently handle high concurrent read volumes when users check results at the end of a match.

### Server-Side Point Calculation
A fundamental architectural decision was to isolate all prediction evaluations and score assignments on the server. We chose this approach to:
1. **Ensure Consistency:** Guarantee that every user sees the exact same global ranking simultaneously, without relying on client-side synchronization.
2. **Prevent Manipulation:** By keeping calculation logic off the browser, bad actors cannot intercept or modify their scores. The server acts as the absolute single source of truth.

## Technical Features
- **Security & Authentication:** JSON Web Tokens (JWT) are used to manage secure, stateless user sessions and authenticate API requests.
- **Asset Management:** The backend incorporates Multer to elegantly handle multipart/form-data, functioning seamlessly within the user flow to process and store profile picture uploads.

## Core Flow: Prediction Lifecycle
This diagram illustrates the lifecycle of a user's prediction to guarantee data integrity and fair play:

```mermaid
flowchart TD
    A([User creates prediction via Vue.js]) -->|"JWT Authed"| B[Prediction stored in Database]
    B --> C{Match countdown ends?}
    C -- "Yes" --> D[Prediction Auto-Locked]
    C -- "No" --> A
    D --> E[Match completes]
    E --> F[Server processes official result]
    F --> G[Server-side point calculation]
    G --> H[Global Ranking updated]
    H --> I([Users view synced Leaderboard])
```

## Folder Structure Analysis
To ensure maintainability as the platform scales, the project is strictly divided into two distinct environments with clearly defined responsibilities.

### Frontend (`/frontend`)
- **`/src/views`**: Page-level Vue components that correspond to app routes (e.g., the global ranking view or the prediction submission dashboard).
- **`/src/components`**: Reusable interface elements (buttons, cards, layout structures) used across different views.
- **`/src/store`**: Manages global client state, ensuring the UI accurately reflects the user's current session and data without redundant API calls.
- **`/src/services`**: Wraps external API interactions, keeping our Vue components clean of HTTP logic.

### Backend (`/backend`)
- **`/routes`**: Defines the HTTP endpoints and maps them to the appropriate controllers.
- **`/controllers`**: Contains the request-handling logic, orchestrating inputs, and formatting responses.
- **`/models`**: Defines the MongoDB schemas (Mongoose) representing our core entities such as Users, Matches, and Predictions.
- **`/middlewares`**: Reusable interceptors for tasks like JWT validation and Multer file upload handling.
- **`/services`**: Encapsulates the heavy business logic—such as the server-side point calculation algorithms—separating it from the controller layer for robust testing and reuse.
