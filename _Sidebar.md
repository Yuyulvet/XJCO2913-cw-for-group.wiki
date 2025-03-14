**Architecture Design**  
- **Server-Side**:  
  - Monolithic architecture (simpler for small team).  
  - RESTful APIs for user/manager interactions.  
- **Database Schema**:  
  - Tables: `Users`, `Bookings`, `Scooters`, `Issues`, `Payments`, `PricingConfig`.  
- **Client-Side**:  
  - Customer Interface: React.js with Mapbox integration.  
  - Manager Interface: Admin dashboard (React + Material-UI).  

**Development Phases**  
- **Sprint 1 (Weeks 1–3): MVP Core Features**  
  - **Goals**:  
    - User registration/login (JWT authentication).  
    - Basic booking system (start/end session).  
    - Scooter map (static mock data).  
  - **Tasks**:  
    - Backend: Set up database, authentication, booking API.  
    - Frontend: Landing page, map UI, payment form.  
    - Testing: Unit tests for APIs (Jest), UI smoke tests.  

- **Sprint 2 (Weeks 4–6): Feature Expansion**  
  - **Goals**:  
    - Real-time scooter tracking (WebSocket integration).  
    - Manager dashboard (user analytics, issue prioritization).  
    - Discount logic (6hr/week threshold).  
  - **Tasks**:  
    - Backend: WebSocket server, analytics endpoints.  
    - Frontend: Dynamic map updates, admin dashboard charts.  
    - Testing: Integration tests (Postman), load testing.  

- **Sprint 3 (Weeks 7–9): Optimization & Deployment**  
  - **Goals**:  
    - Automated pricing configuration (manager interface).  
    - Containerization (Docker).  
    - Accessibility compliance (WCAG 2.1).  
  - **Tasks**:  
    - DevOps: Dockerfile setup, GitHub Actions pipeline.  
    - Frontend: Aria labels, keyboard navigation.  
    - Final regression testing.  