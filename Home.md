## Meeting 1: Sprint Kickoff & Requirement Clarification  
**Date**: February 24, 2025 | 2:00-3:30 PM  
**Attendees**:  
Scrum Master: Zhan jiachen  
Frontend Engineer: Yu Jinghao  
Backend Engineer: Yuan Rui  
Test Engineer: Lu Yulin  
Document Engineer: Li Qifeng

### Agenda:
1. Review product backlog priorities  
2. Finalize Sprint 1 scope  
3. Align technical requirements  

### Key Decisions:
1. **Core User Flow Priority**:  
   Must-have: Registration → Map View → Booking → Payment  
   Nice-to-have: Statistics dashboard deferred to Sprint 2  

2. **Backend Requirements**:  
   New endpoints needed:  
     ✅ `/api/scooters` (GET) - Real-time scooter locations  
     ✅ `/api/bookings` (POST/PATCH) - Booking lifecycle management  
     ✅ `/api/payments/webhook` - Stripe integration  

3. **Frontend-Backend Alignment**:  
   Agreed on API response format:  
     ```json
     {
       "id": "SCOOTER_001",
       "coordinates": [51.5074, -0.1278],
       "battery": 85,
       "status": "available"
     }
     ```
   - Map implementation:  
     • Use Mapbox GL JS with clustering  
     • Mock data for initial development  

4. **Technical Constraints**:  
   ⚠️ Payment gateway timeouts must be handled both frontend (UI) and backend (async jobs)  
   ⚠️ Shared database schema must be finalized by February 28  

### Action Items:
| Task | Assignee | Due Date |  
|------|----------|----------|  
| Design database schema | Yu Jinghao | Feb 25 |  
| Create API documentation | Yu Jinghao  Yuan Rui | Feb 26 |  
| Implement map prototype | Yuan Rui | Feb 27 |  

---

## Meeting 2: Technical Design Review  
**Date**: February 28, 2025 | 10:00-11:15 AM  
**Attendees**:  
Scrum Master: Zhan jiachen  
Frontend Engineer: Yu Jinghao  
Backend Engineer: Yuan Rui  
Test Engineer: Lu Yulin  
Document Engineer: Li Qifeng  

### Reviewed Components:
1. **Database Schema**:  
   Added `price_configurations` table for manager controls  
   Normalized user/bookings relationship  

2. **Authentication Flow**:  
   ```mermaid
   graph TD
     A[User Login] --> B{JWT Valid?}
     B -->|Yes| C[Access Resources]
     B -->|No| D[Redirect to Login]
   ```

3. **Key Technical Choices**:  
   Selected SQLite over PostgreSQL for rapid iteration  
   Adopted Swagger for API documentation  
   Implemented Redis for session caching  

### Risk Mitigation:  
⚠️ Backend team to implement rate limiting for `/api/scooters` endpoint  
⚠️ Frontend to add loading states for map interactions  

---

## Meeting 3: Cross-Team Sync  
**Date**: March 5, 2025 | 3:00-3:45 PM  
**Attendees**:  
Scrum Master: Zhan jiachen  
Frontend Engineer: Yu Jinghao  
Backend Engineer: Yuan Rui  
Test Engineer: Lu Yulin  
Document Engineer: Li Qifeng

### Progress Update:
| Component | Status | Blockers |  
|-----------|--------|----------|  
| Payment Gateway | 70% | Stripe test credentials needed |  
| Map Features | 85% | Cluster performance optimization |  
| Auth System | 100% | Ready for integration |  

### Interface Changes:  
- Updated booking response format:  
  ```typescript
  interface Booking {
    id: string;
    start_time: ISO8601;
    scooter_id: string;
    cost: number;
  }
  ```

### Adjustments:  
➡️ Added 2 story points for error handling implementation  
➡️ Scheduled pair programming session for payment integration  

---

## Meeting 4: Sprint Review Preparation  
**Date**: March 9, 2025 | 2:00-3:00 PM  
**Attendees**:  
Scrum Master: Zhan jiachen  
Frontend Engineer: Yu Jinghao  
Backend Engineer: Yuan Rui  
Test Engineer: Lu Yulin  
Document Engineer: Li Qifeng

### Demo Plan:  
1. **User Journey**:  
   Register → View map → Book scooter → Make payment  
2. **Key Metrics**:  
   API response time: <500ms  
   Test coverage: 65% backend / 45% frontend  

### Improvement Backlog:  
1. Optimize map render performance  
2. Implement payment failure email notifications  
3. Add input validation for booking dates  

---
