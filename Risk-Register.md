# Risk Register

This risk register identifies the main project risks currently known for the CBRIN Event Space Smart Platform. It focuses on risks that could affect delivery, technical feasibility, user experience, or scope.

---

## Risk Definitions

### 1. Wireless Sharing Reliability
**Definition:**  
The system’s main connection method may not work consistently across target devices or room conditions, causing presenters to fail or struggle to get content onto the screen.

**Why this is a risk:**  
Wireless sharing is a core part of **Connection Mode**, and the system is expected to support common laptops and phones while remaining quick and reliable. :contentReference[oaicite:0]{index=0}

### 2. Latency Expectations
**Definition:**  
Even if wireless sharing works, the connection or display response time may be too slow to meet stakeholder expectations for an “instant” and low-friction presentation experience.

**Why this is a risk:**  
The project places strong emphasis on speed and ease of use, so noticeable delay could undermine the overall value of the system.

### 3. Booking API Dependency
**Definition:**  
The booking-information feature may be delayed, limited, or blocked because it depends on an external booking system, API, or data source outside the team’s control.

**Why this is a risk:**  
The billboard is expected to show current room-booking information, but this depends on the availability and accessibility of existing booking data.

### 4. Hardware Cost and Feasibility
**Definition:**  
The chosen companion computer or hardware setup may be too expensive, too weak, or otherwise unsuitable for reliable deployment in the event room.

**Why this is a risk:**  
Because the display has no built-in computer, the project depends on selecting an external device that balances performance, wireless capability, reliability, and cost. :contentReference[oaicite:1]{index=1}

---

## Risk Register Table

| Risk ID | Risk | Description | Cause / Trigger | Likelihood | Impact | Risk Level | Mitigation / Response | Contingency |
|---|---|---|---|---|---|---|---|---|
| **R1** | Wireless sharing reliability | Wireless presentation may not work consistently across common user devices, causing failed or unstable screen sharing. | Different device types, sharing protocols, and room or network conditions may behave inconsistently. | High | High | High | Investigate wireless-sharing approaches early, test common target devices, narrow MVP device priorities where necessary, and retain HDMI as a required fallback path. | If wireless sharing proves unreliable, shift MVP emphasis toward file upload and HDMI fallback. |
| **R2** | Latency expectations | Connection or display response may be too slow for a smooth presenter experience, even if sharing technically works. | Wireless overhead, network conditions, or hardware limitations may make setup feel too slow. | Medium | High | High | Include latency as a key criterion when evaluating technical approaches, test candidate solutions early, and confirm acceptable performance expectations with the client. | If latency remains unacceptable, recommend a fallback-first MVP approach with lower-latency connection options. |
| **R3** | Booking API dependency | Booking-aware display functionality may be blocked or delayed because it relies on an external booking system or API. | The team may not receive API access, documentation, sample data, or stable integration support in time. | Medium | High | High | Confirm early what booking data exists, who controls it, and what integration pathway is available; design the billboard so it still works without live booking integration. | Use mock or static booking data in the prototype and keep full booking integration outside the initial MVP if necessary. |
| **R4** | Hardware cost and feasibility | The selected mini PC or companion computer may be too costly, underpowered, or operationally unsuitable for the room setup. | The entire platform depends on an external device, and the hardware must balance performance, reliability, wireless support, and cost. | Medium | High | High | Research and compare a shortlist of hardware options against cost, ports, wireless capability, reliability, and deployment practicality. | Recommend a staged option set, including a preferred device and a lower-cost fallback option. | :contentReference[oaicite:2]{index=2}

---

## Summary

At this stage, the most significant risks are wireless-sharing reliability, latency, dependency on external booking data, and hardware selection. These risks should be addressed early in the project through technical investigation, stakeholder clarification, and fallback planning. This will reduce the chance that stretch features or uncertain dependencies affect delivery of the core presentation and billboard functionality.