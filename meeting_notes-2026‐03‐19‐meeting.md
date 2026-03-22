## Meeting Notes 1

---

## 1. Users and Key Scenarios

### 1.1 Target Users
- Event organisers (users who book the room)
- Guest presenters / speakers
- CBRIN staff (light use of the dashboard)

### 1.2 Core User Journey
1. User enters the room  
2. User views instructions displayed on the screen  
3. User connects a device (wireless, file upload, or HDMI)  
4. User starts the presentation within a few minutes  

Primary focus: delivering a fast and simple content sharing experience.

---

## 2. System Scope

### 2.1 In Scope
- Screen sharing system (wireless sharing, file upload, HDMI fallback)
- Large display interface (screen UI)
- Lightweight dashboard for content management

### 2.2 Out of Scope
- Room booking system (already exists)

Integration with the existing booking system will be done via API to retrieve:
- Current event information
- Upcoming events

---

## 3. Devices and Usage Context

### 3.1 Common Devices
- Laptops (Windows and macOS)
- Smartphones (iOS and Android)

### 3.2 Connection Methods
- WiFi (primary method)
- Wireless adapters
- HDMI cable (fallback option)

---

## 4. Network and Connection Requirements

- Network environment: standard WiFi
- Wireless connectivity is the primary method

Connection latency requirement:
- Should be as low as possible (near real-time)

### 4.1 Multi-Device Usage
- Only one active device at a time
- No requirement for multi-user switching

---

## 5. Platform and Technical Direction

### 5.1 System Approach
- Build a new standalone system
- No reliance on proprietary or existing platforms

### 5.2 Hardware Constraints
- Companion device (mini PC) budget:
  - Below 1000 AUD

### 5.3 Integration
- Integration with existing booking system via API
- No additional integrations required

---

## 6. Dashboard and Access Control

### 6.1 Dashboard Design
- Simple and easy-to-use interface
- Designed for non-technical users

### 6.2 Access Control
- No complex authentication required
- Open access or minimal protection (e.g. simple access code)

Design priority: usability over security complexity.

---

## 7. Content Management

### 7.1 Content Types
- Upcoming events
- Current room schedule
- Community highlights
- Partner and sponsor logos
- Branding visuals

### 7.2 Update Frequency
- Approximately once per month

### 7.3 Content Ownership
- Managed by CBRIN staff after handover
- System should support easy updates and maintenance

---

## 8. UI and Branding

- Follow the visual style of the CBRIN website
- Use templates where appropriate
- Maintain a clean, professional, and consistent design

---

## 9. Constraints and Design Priorities

### 9.1 High Priority
- Fast and reliable screen sharing
- Extremely simple user experience
- Clear on-screen instructions

### 9.2 Medium Priority
- Clean and visually appealing display interface
- Easy-to-use content management

### 9.3 Low Priority
- Advanced access control mechanisms
- Complex system integrations

---

## 10. Summary

The goal of this project is to develop a smart event space display system that:

- Enables fast and seamless screen sharing  
- Automatically switches between presentation mode and idle mode  
- Provides a simple dashboard for content management  
- Integrates with the existing booking system via lightweight API usage  

Overall objective:
Reduce friction during presentations and improve the usability of CBRIN event spaces.

---