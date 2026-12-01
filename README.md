<p align="center">
 <img src="./diagrams/my-logo.svg" width="300" alt="Loadlink logo"/>
</p>
<h1 align="center">Loadlink</h1>

<p align="center"><b>Peer-to-peer courier platform: travellers with spare luggage space carry small parcels for vendors, at a fraction of normal shipping cost.</b></p>

<p align="center">
  <img src="./docs/screenshots/home-desktop.png" alt="Loadlink — trips feed" width="900"/>
</p>

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-000000?logo=express&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white">
</p>

> **Live demo:** currently offline (the Railway deployment was retired). Screenshots below are from the bundled frontend in `public/app`; run it locally with the steps further down.

## The problem

Shipping small, light goods between cities is disproportionately expensive for small vendors and their customers. Meanwhile, thousands of people travel the same routes every day with empty space in their bags.

Loadlink connects the two. Travellers post their trips, vendors request to ship on a trip, and the shipment is tracked until it is marked as received.

## Features

- **Trips feed**: browse top and recent trips (route, departure/arrival, starting price) and request to ship on one
- **Post a trip**: travellers publish an upcoming journey with available space
- **Shipment lifecycle**: create, cancel, and mark a shipment as received
- **Live location**: travellers push geolocation updates, and the trip page shows the route and the shipment's location history on a map
- **Auth**: sign up and log in with JWT access tokens plus refresh tokens stored in Redis
- **Hardened API**: Helmet, rate limiting, input sanitisation (DOMPurify/validator), compression, CORS

## Tech stack

| Layer | Tech |
| --- | --- |
| API | Node.js, Express, TypeScript |
| Data | MongoDB with Mongoose, Redis (token store) |
| Auth | JWT access and refresh tokens, bcrypt |
| Frontend | HTML, CSS and vanilla JS served by Express (`public/app`) |
| Design | Clean Architecture, Domain-Driven Design, SOLID |

## Screenshots

| Trips feed | Trip detail and live tracking |
| --- | --- |
| <img src="./docs/screenshots/home-desktop.png" alt="Trips feed"/> | <img src="./docs/screenshots/trip-desktop.png" alt="Trip detail with map"/> |
| **Sign up** | **About** |
| <img src="./docs/screenshots/signup-desktop.png" alt="Sign up"/> | <img src="./docs/screenshots/about-desktop.png" alt="About page"/> |

<p align="center">
  <img src="./docs/screenshots/home-mobile.png" width="220" alt="Trips feed, mobile"/>
  &nbsp;&nbsp;
  <img src="./docs/screenshots/trip-mobile.png" width="220" alt="Trip detail, mobile"/>
</p>

## Running locally

Prerequisites: Node.js 18+, a MongoDB instance and a Redis instance (local or hosted).

```bash
git clone https://github.com/prosper20/Loadlink.git
cd Loadlink
cp .env.example .env     # fill in DB, Redis and app-secret values
npm install
npm run dev              # http://localhost:3000
```

Production build: `npm run build && npm start`.

To preview only the frontend without a database, serve the static app:

```bash
npx serve public/app
```

## Project structure

```
src/
├── modules/
│   ├── users/      # domain, useCases, repos, mappers, dtos, infra, services
│   └── shipping/   # domain, useCases, repos, mappers, dtos, infra, subscriptions
├── shared/         # core (Result, Guard), domain (AggregateRoot, events), infra (http, database)
└── config/
public/app/         # static frontend
```

### Architecture

To separate concerns, the application was built with a Clean Architecture. It is divided into Domain, Application, Infrastructure layers and the User Interface which constitute part of the frontend.

**Clean Architecture**: This architecture ensures a clear separation of logic, preventing the mixing of infrastructure and domain code. It enhances maintainability and scalability.

<img width="1586" alt="Frame 8 (1)" src="./diagrams/clean-architecture.png">

**DDD**: DDD divides our application into subdomains, focusing on core concepts and their related concerns, promoting a cohesive codebase for better organization.

#### User Subdomain

The User subdomain focuses on user-related concepts, including authentication, roles, identity, access management, and more. Here are some of the key concepts that will exist within this subdomain at each architectural layer:

- **Domain Layer**:

  - User (Aggregate Root)
  - UserEmail (Value Object)
  - UserCreated (Domain Event)

- **Application Layer**:

  - CreateUserUseCase (Use Case)
  - GetUserByUserName (Use Case)

- **Adapter Layer**:

  - IUserRepo (Repository Interface Adapter)

- **Infrastructure Layer**:
  - MongooseUserRepo (Concrete Implementation using Mongoose)
  - UserDTO (Data Transmission Objects)

#### Shipping Subdomain

The Shipping subdomain is primarily concerned with the process of creating shipments and shipping products. The concepts within this subdomain do not overlap with those in the User subdomain. Here are some key concepts related to the Shipping subdomain:

- **Domain Layer**:

  - Sender (or Vendor)
  - Traveler
  - Shipment
  - Location

- **Application Layer**:

  - CreateShipmentUseCase (Use Case)
  - ShipProductUseCase (Use Case)
  - FindTravelersForShipmentUseCase (Use Case)

- **Adapter Layer**:

  - ISenderRepo (Repository Interface Adapter)
  - ITravelerRepo (Repository Interface Adapter)
  - IShipmentRepo (Repository Interface Adapter)
  - ILocationRepo (Repository Interface Adapter)

- **Infrastructure Layer**:
  - MongooseSenderRepo (Concrete Implementation using Mongoose)
  - MongooseTravelerRepo (Concrete Implementation using Mongoose)
  - MongooseShipmentRepo (Concrete Implementation using Mongoose)
  - MongooseLocationRepo (Concrete Implementation using Mongoose)

### APIs

- **/users**

  - **/api/v1/users**
    - POST: Create a new user account.
      - Description: Clients can use this endpoint to register new users in the system.
  - **/api/v1/users/me**
    - GET: Get the currently authenticated user.
  - **/api/v1/users/login**
    - POST: Log in and receive an access token + refresh token.

- **/travelers**

  - **/api/v1/travelers**
    - GET: Retrieve a list of available travelers.
      - Description: Clients can request a list of travelers who are available for shipping.
  - **/api/v1/travelers/pair**
    - POST: Connect a user with a traveler for shipping.
      - Description: Users can create shipping requests and connect with travelers for the transportation of goods.

- **/shipments**

  - **/api/v1/shipments**
    - POST: Create a shipment.
      - Description: Travelers can create shipments after accepting requests for shipping.
  - **/api/v1/shipments**
    - GET: Retrieve a list of available shipments.
      - Description: Users and Travelers can request a list of the shipments they created.
  - **/api/v1/shipments/cancel**
    - POST: Cancel a shipment.
      - Description: Users can cancel shipments before the journey starts.
  - **/api/v1/shipments/received**
    - POST: Mark shipment as delivered.
      - Description: Users can mark a shipment as delivered after goods have been received.

- **/locations**

  - **/api/v1/location**
    - POST: Receive geolocation data from travelers.
      - Description: Travelers can update the current location of the shipment.
  - **GET: Get location history.**

    - Description: This endpoint provides a list of the major locations of the shipment.

## DDD Data Models

### Entities:

- User
- Traveler
- Shipment
- Location

### Value Objects:

- UserName
- UserEmail
- UserId
- UserPassword
- Latitude
- Longitude
- Description
- AccountNumber
- BankName
- Amount

## User Stories

### User Story 1: User Registration

As a user, I want to create an account on LoadLink to access its features.

### User Story 2: Find a Traveler

As a user, I want to search for available travelers who can transport my goods, specifying the destination, pickup, and delivery times.

### User Story 3: Accept request

As a traveler, I want to view and accept shipping requests from users for trips I plan to make.

### User Story 4: View Shipping History

As a user, I want to see my shipping history, including past shipments, to keep track of my transactions.

## Initial mockup for mobile screens

<p align="center">
  <img src="./diagrams/Review%20details%20(4).png" width="250" alt="Tracking page (mobile view)"/>
  <img src="./diagrams/Review%20details%20(1).png" width="250" alt="User Dashboard (mobile view)"/>
  <img src="./diagrams/Review%20details%20(2).png" width="250" alt="Orders Page (mobile view)"/>
</p>

## Contributing

Contributions are welcome! Open issues, bugs, and enhancements are all listed on the issues tab and labeled accordingly. Feel free to open bug tickets and make feature requests.

## Contributors ✨

Built and maintained by:

<table>
  <tr>
    <td align="center"><a href="https://www.linkedin.com/in/bobson-prosper-paebi"><img src="./diagrams/bobson.png" width="100px;" alt=""/><br /><sub><b>Bobson Prosper</b></sub></a><br /><a href="#" title="Code">💻</a></td>
  </tr>
</table>
