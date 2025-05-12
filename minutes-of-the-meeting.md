---

## 1. Sprint Planning Meeting
**Date**: 2025-2-24  
**Time**: 10:00 AM - 11:30 AM  
**Attendees**:
Scrum Master: Zhan jiachen  
Frontend Engineer: Yu Jinghao  
Backend Engineer: Yuan Rui  
Test Engineer: Lu Yulin  
Document Engineer: Li Qifeng

### Agenda:
1. Review product backlog priorities
2. Break down Sprint 1 tasks
3. Define API contracts between frontend/backend

### Discussion:
- **Backend Requirements**:
  - Implement JWT-based user authentication system
  - Design database schema for `Users` and `Scooters` tables
  - Create booking API endpoints: `/bookings/start`, `/bookings/end`
  - Mock scooter location data (CSV file integration)

- **Frontend Requirements**:
  - Registration/login page with form validation
  - Map UI integration (Mapbox SDK) using mock coordinates
  - Booking flow: "Start Ride" → Timer → "End Ride" buttons

- **Agreements**:
  - Use RESTful API standards
  - Authentication headers format: `Bearer <token>`
  - Coordinate system: WGS84 (latitude/longitude)

### Action Items:
| Task | Owner | Deadline |
|------|-------|----------|
| Set up SQLite database | Yuan Rui | 2025-2-27 |
| Design login page UI | Yu Jinghao | 2023-2-27 |
| Create API documentation | Yuan Rui / Yu Jinghao | 2023-2-28 |

---

## 2. Daily Standup 
**Date**: 2025-2-28
**Time**: 9:15 AM - 9:30 AM  
**Attendees**:
Scrum Master: Zhan jiachen  
Frontend Engineer: Yu Jinghao  
Backend Engineer: Yuan Rui  
Test Engineer: Lu Yulin  
Document Engineer: Li Qifeng 

### Updates:
- **Yuan Rui (Backend)**:
  - Completed: User model with email/password encryption
  - Next: Implement token refresh mechanism
  - Blockers: Need UI team's input on error code formats

- **Yu Jinghao (Frontend)**:
  - Completed: Login page layout
  - Next: Connect login API
  - Blockers: Waiting for `/auth/login` endpoint documentation

- **Yuan Rui / Yu Jinghao**:
  - Completed: Jest testing framework setup
  - Next: Write auth API test cases

### Decisions:
- Agreed on HTTP error codes:
  - `401 Unauthorized` for token issues
  - `409 Conflict` for duplicate bookings

---

## 3. API Design Meeting
**Date**: 2025-3-4  
**Time**: 2:00 PM - 3:00 PM  
**Attendees**: 
Scrum Master: Zhan jiachen  
Frontend Engineer: Yu Jinghao  
Backend Engineer: Yuan Rui  
Test Engineer: Lu Yulin  
Document Engineer: Li Qifeng 

### Key Discussion Points:
1. **Booking Endpoint Specifications**:
```json
// Request (POST /bookings/start)
{
  "user_id": "UUID",
  "scooter_id": "UUID",
  "start_time": "ISO8601"
}

// Response
{
  "booking_id": "UUID",
  "estimated_cost": 2.50
}
```

2. **Real-time Updates**:
- Frontend will poll `/bookings/status` every 30s
- Backend to calculate elapsed time/dynamic pricing

3. **Edge Cases**:
- Handle concurrent bookings for same scooter
- Session timeout after 15min inactivity

### Outcomes:
- Swagger documentation to be hosted at `/api-docs`
- Frontend will provide loading states during API calls

---

## 4. Sprint Review Preparation
**Date**: 2025-3-8  
**Time**: 4:00 PM - 5:00 PM  
**Attendees**:
Scrum Master: Zhan jiachen  
Frontend Engineer: Yu Jinghao  
Backend Engineer: Yuan Rui  
Test Engineer: Lu Yulin  
Document Engineer: Li Qifeng 

### Demo Checklist:
1. User Registration Flow
   - [x] Email validation
   - [ ] Password strength meter

2. Booking Simulation
   - [x] Start booking with mock scooter
   - [ ] End booking cost calculation

3. Known Issues:
   - Map markers disappear on zoom
   - Database latency >500ms on bulk inserts

### Feedback from PO:
- Prioritize payment integration in Sprint 2
- Add "Forgot Password" to MVP scope

---

## 5. Retrospective
**Date**: 2025-3-10  
**Time**: 10:00 AM - 10:45 AM  
**Attendees**:
Scrum Master: Zhan jiachen  
Frontend Engineer: Yu Jinghao  
Backend Engineer: Yuan Rui  
Test Engineer: Lu Yulin  
Document Engineer: Li Qifeng 

### What Went Well:
- Daily standups kept team aligned
- Git feature branch workflow prevented conflicts

### Improvements:
- Earlier involvement of TE/DE in design phase
- Need better API versioning strategy

### Action Plan:
- Adopt "contract-first" development in Sprint 2
- Schedule pair programming for payment module

---

## 6. Weekly Development Meeting Minutes

**Date**: 2025-3-21  
**Time**: 10:00 AM - 10:45 AM  
**Attendees**:
Scrum Master: Zhan jiachen  
Frontend Engineer: Yu Jinghao  
Backend Engineer: Yuan Rui  
Test Engineer: Lu Yulin  
Document Engineer: Li Qifeng 

### Agenda
1. Progress update on current development
2. Current technical issues
3. Next phase planning

### Completed Work
- Successfully integrated **Amap API** into local deployment environment  
  ✅ Ensures real-time updates of map data within the application  
  ✅ Completed stress testing for API stability

### Issues Encountered
- **Registration Page Bug**  
  🔴 Intermittent server connection failures during user sign-up  
  ⚠️ Temporary workaround: Manual server restart (not scalable)

### Next Steps
#### User-Facing Development
1. **Priority**: Fix registration page connectivity issues  
2. Implement **booking system synchronization** with existing scooters on map  

#### Admin Panel Development
1. Develop **user feedback analytics dashboard**  
2. Enhance **real-time status updates**  

### Action Items:
| Task | Owner | Deadline |
|------|-------|----------|
| Fix registration API | Yuan Rui | 2025-3-30 |
| Booking system integration | Yu Jinghao | 2023-3-30 |
| Feedback dashboard prototype | Li Qifeng | 2023-3-31 |

---

## 7.Sprint Review Meeting

**Date:** 2025-4-1  
**Time:** 10:00 AM - 10:45 AM  
**Attendees:**  
- Scrum Master: **Zhan Jiachen**  
- Frontend Engineer: **Yu Jinghao**  
- Backend Engineer: **Yuan Rui**  
- Test Engineer: **Lu Yulin**  
- Document Engineer: **Li Qifeng**  

### 🚨 Issues Identified
1. **Configuration Loading Bug**  
   - `npm run dev` fails to load configurations from `vite.config.js` *(Reported by: **Yuan Rui**)*  

### ✅ Completed Tasks
1. **Core Development Progress**  
   - Basic implementation of program functionalities and page design completed *(All members)*  
2. **Frontend Testing**  
   - Unit tests developed for 6 Vue components using **Jest** and **Vue Test Utils** *(Lu Yulin)*  

### 📅 Next Steps
1. **Bug Resolution**  
   - Fix `vite.config.js` configuration loading issue *(Owner: **Yuan Rui**)*  
2. **Feature Enhancement**  
   - Add and refine required program functionalities *(Owners: **Yuan Rui, Yu Jinghao**)*  
3. **Testing Improvements**  
   - Implement **Cypress** end-to-end testing to cover full user workflows *(Owner: **Lu Yulin**)*  
   - Use **axios-mock-adapter** to mock backend APIs for reliable testing *(Owner: **Lu Yulin**)*  

---

## 8. Sprint Review Meeting Minutes

### Meeting Details
**Date:** April 18, 2025  
**Time:** 10:00 AM - 10:45 AM (UTC+8)  
**Attendees:**
- Scrum Master: Zhan Jiachen
- Frontend Engineer: Yu Jinghao
- Backend Engineer: Yuan Rui
- Test Engineer: Lu Yulin
- Document Engineer: Li Qifeng

### Work Progress

#### Frontend Development
- **Bug Fixes:** Partially resolved frontend interface matching issues
- **UI Optimization:** 
  - Enhanced map positioning accuracy
  - Improved user interaction experience
- **Feature Development:**
  - Added "Instant Rental" and "In-Store Rental" modes for vehicle services
  - Refined electric scooter status descriptions

#### Backend Development
- **System Stability:** Resolved persistent backend server connection failures
- **Core Module Delivery:** 
  - Completed user authentication system integration
  - Fixed Vue3/Vue2 compatibility issues affecting database communication
- **Current Status:** 
  - Basic functions (registration/login/console access) operational
  - Pending: Advanced feature API integration (vehicle dispatch/order processing)

#### Quality Assurance Report

##### Testing Coverage and Issues
| Component          | Coverage Highlights                                                                 | Identified Issues                                                                 |
|--------------------|-------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| **Login.vue**      | Form validation, API calls, redirection logic                                      | Incomplete ElMessage simulation; Missing network error scenarios                  |
| **ScooterMap.vue** | Map initialization, scooter list rendering, low-battery UI logic                   | Untested marker click events; Missing AMap data loading mocks                     |
| **PaymentHistory** | Tab switching, status labels, pagination                                           | Untested payment details popup; Missing subscription cancellation confirmation    |
| **Profile.vue**    | Edit mode toggle, password validation, phone format checks                         | Unverified API save scenarios                                                     |
| **Register.vue**   | User/admin type switching, password matching logic                                 | Missing admin invite code validation                                              |

#### Quality Metrics
- **Coverage:** 
  - Core logic: 78% 
  - Base rendering: 95%
- **Critical Risks:** 
  - Third-party AMap library dependency instability
  - Incomplete API simulations affecting test reliability

### Next Steps
1. **Testing Optimization**
   - Implement unified API mocking with axios-mock-adapter
   - Expand boundary condition testing (invalid emails, long usernames)
   - Develop Cypress E2E test suites for core workflows

2. **Feature Development**
   - Prioritize advanced API integration for backend systems
   - Address frontend test coverage gaps in interactive elements

3. **Risk Mitigation**
   - Establish fallback strategy for AMap dependencies
   - Schedule peer review for critical authentication modules

---

## 9. Electric Scooter Rental System - Sprint Review Meeting

**Date:** 2025-4-30  
**Time:** 10:00 AM - 10:45 AM  
**Attendees:**  
- Scrum Master: **Zhan Jiachen**  
- Frontend Engineer: **Yu Jinghao**  
- Backend Engineer: **Yuan Rui**  
- Test Engineer: **Lu Yulin**  
- Document Engineer: **Li Qifeng**  

### Completed Features

#### 1. Long-term Rental Functionality
- **Charger requirement:** Mandatory charger allocation for long-term rentals.
- **Battery differential calculation:** Automatic fee adjustment based on battery level difference at return.
- **Discount incentive:** Special pricing for long-term rentals to attract customers.

#### 2. Localization & Language Support
- Implemented **UK localization** (currency in GBP, date format DD/MM/YYYY).
- Added **English/Chinese language toggle** across the system.

#### 3. User Guidance & Legal Notices
- Added two mandatory prompts:
  1. **Pre-rental notice** displayed post-login/registration.
  2. **Safety disclaimer**: 
     - Helmets required (waiver of liability if ignored)
     - Penalties for scooter damage (credit card binding enforced)
     - Age restriction (users under 16 require guardian approval)

#### 4. Insurance Recommendation
- Integrated optional insurance purchase interface with **third-party international insurers**.
- Non-intrusive "goodwill reminder" design for insurance offers.

### Core System Implementation Status

#### Booking System
- **Random allocation** or **map-based selection** of scooters.
- **Order history** with active/past rentals and manual termination capability.

#### Issue Reporting
- Automatic **scooter lockout** upon fault reporting (status: *Under Maintenance*).

#### Geolocation Features
- Real-time **scooter tracking** via integrated map.
- **Current location pinning** with one-click functionality.

#### Admin Dashboard
| Module          | Capabilities                               |
|-----------------|--------------------------------------------|
| Analytics       | Revenue, rental duration distribution     |
| User Management | User profiles, activity monitoring        |
| Order Tracking  | Live/past orders, issue resolution        |
| Scooter Control | Status updates, CRUD operations, GPS view |
