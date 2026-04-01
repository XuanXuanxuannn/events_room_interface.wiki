# Functional Requirements

These requirements describe what the system must do, including its inputs, outputs, interfaces, responses to events, and expected behaviour.

## FR1. Dual-Mode Operation
The system shall operate in two modes:
- **Connection Mode** for active presentation use.
- **Screensaver/Billboard Mode** when the screen is not being used.

## FR2. Wireless Sharing
The system shall allow users to connect and share content wirelessly from commonly used personal devices such as laptops and phones. The solution should support cross-platform workflows similar to AirPlay or screen-sharing systems. :contentReference[oaicite:0]{index=0}

## FR3. Local-Network File Upload
The system shall allow users to upload presentation files through a simple webpage or app on the local network. At minimum, supported file types shall include:
- PowerPoint
- PDF

## FR4. HDMI Fallback
The system shall support an HDMI-based fallback connection method when wireless sharing is unavailable or unsuitable.

## FR5. On-Screen Connection Guidance
The system shall display clear, friendly, and easy-to-follow instructions for each available connection option so that users can connect with minimal confusion.

## FR6. Automatic Mode Switching
The system shall detect when a user is attempting to connect and automatically switch from Screensaver/Billboard Mode to Connection Mode. When the screen is no longer actively in use, it shall return to Screensaver/Billboard Mode.

## FR7. Billboard Content Display
In Screensaver/Billboard Mode, the system shall display rotating CBRIN content, including:
- upcoming events
- community highlights or facts
- partner and sponsor logos
- current or upcoming room booking information
- branded visuals

## FR8. Content Rotation
The billboard shall rotate through content items automatically on a timer.

## FR9. Booking Information Integration
The system shall display information about what is booked in the room today, along with related upcoming event information, by retrieving data from an existing booking system or API. The core version shall not require the development of a standalone booking platform. :contentReference[oaicite:1]{index=1}

## FR10. Staff Content Update Dashboard
The system shall provide a simple dashboard or content manager that allows CBRIN staff to update billboard content without coding.

## FR11. Simple and Open Access Model
The system shall support an open and simple usage model with minimal or no login or access-control barriers for routine use.

## FR12. Single Active Presenter
The system shall support one active connected or presenting device at a time in the initial version.

## FR13. Companion Device Deployment
The system shall run on a dedicated companion computer or mini PC connected to the event-room LED display via HDMI.

## FR14. Hardware Recommendation
The project shall include research and recommendation of a suitable companion computer option, balancing:
- performance
- wireless capability
- reliability
- cost

## FR15. Stretch-Goal Exclusion from MVP
The initial core system shall not depend on implementing full room-booking workflows, layout selection, or AV sound presets, as these are considered stretch goals rather than core MVP scope. :contentReference[oaicite:2]{index=2}

---

# Non-Functional Requirements

These requirements describe the quality attributes of the system and how well it must perform its functions.

## NFR1. Usability
The system shall be simple enough for room users to understand without staff assistance in normal cases. The intended experience is one of minimal effort and minimal confusion. :contentReference[oaicite:3]{index=3}

## NFR2. Low Latency
Connection and presentation startup delay shall be kept as low as possible, so that the system feels close to instant in normal operation.

## NFR3. Reliability
The system shall allow users to get content on screen quickly and reliably, and shall provide a smooth fallback path when wireless sharing does not work.

## NFR4. Cross-Platform Compatibility
The system should support common user devices, especially:
- Windows
- macOS
- iPhone
- Android

## NFR5. Maintainability
The system shall be easy for CBRIN staff to maintain and update after handover, particularly in relation to billboard content management.

## NFR6. Simplicity of Administration
Administrative interaction shall remain lightweight, with minimal training required and no need for complex access-control workflows.

## NFR7. Affordability
The recommended hardware and software solution shall fit within a low-thousands-level budget and balance cost against performance and reliability.

## NFR8. Visual Quality
The billboard mode shall appear polished and professional, and content shall display at full resolution.

## NFR9. Branding Consistency
The screen interface and billboard visuals should align with CBRIN branding or existing website style where practical.

## NFR10. Network Suitability
The system shall operate effectively within the room’s Wi-Fi and wireless environment and account for the presence of a wireless adapter.

## NFR11. Scalability for Future Extension
The system architecture should allow future extension for stretch goals such as deeper booking interaction or AV presets, even though these are not part of the initial MVP.

## NFR12. Stakeholder Fit
The proposed solution shall be tailored to CBRIN’s actual event-space workflow rather than replicating generic enterprise meeting-room complexity. :contentReference[oaicite:4]{index=4}
