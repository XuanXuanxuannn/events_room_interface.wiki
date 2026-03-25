# Project Vision

The CBRIN Event Space Smart Platform aims to make CBRIN’s event rooms easier to use by providing a simple screen-sharing and display system that helps users connect quickly, present with minimal confusion, and show branded room and event information when the screen is idle. The platform should be low-cost, easy to operate, require little or no access control, and integrate with existing booking information through API-based display rather than becoming a full booking system itself.

---

# Functional Requirements

These describe what the system must do, in terms of input, output, interface, response to events, and clear/precise behavior.

## FR1. Dual-mode operation
The system shall operate in two modes:
1. Connection Mode for active presentation use.
2. Screensaver/Billboard Mode when the screen is not being used.

## FR2. Wireless sharing
The system shall allow a user to connect and share content wirelessly from commonly used personal devices such as laptops and phones. The brief explicitly expects cross-platform support similar to AirPlay/ScreenShare-style workflows.

## FR3. Local-network file upload
The system shall allow a user to upload presentation files through a simple web page or app on the local network. At minimum, PowerPoint and PDF must be supported.

## FR4. HDMI fallback
The system shall support an HDMI-based fallback connection path when wireless sharing is unavailable or unsuitable.

## FR5. On-screen connection guidance
The system shall display clear, friendly, easy-to-follow instructions for each available connection option.

## FR6. Automatic mode switching
The system shall detect when a user is trying to connect and switch modes automatically between Connection Mode and Screensaver Mode.

## FR7. Billboard content display
The system shall display rotating content including:
- upcoming events  
- community highlights  
- partner and sponsor logos  
- booking information  
- branded visuals  

## FR8. Content rotation
The billboard shall rotate through content items automatically.

## FR9. Booking integration
The system shall retrieve booking information from an existing API rather than building a new booking system.

## FR10. Staff dashboard
The system shall provide a simple dashboard for staff to update content without coding.

## FR11. Simple access
The system shall require minimal or no login barriers.

## FR12. Single presenter
The system shall support one active presenter at a time.

## FR13. Companion device
The system shall run on a mini PC connected via HDMI.

## FR14. Hardware recommendation
The project shall include evaluation of suitable hardware options.

## FR15. MVP scope
Stretch features (booking system, AV presets) are excluded from the initial MVP.

---

# Non-functional Requirements

These describe the quality of the system.

## NFR1. Usability
The system shall be simple and intuitive with minimal user confusion.

## NFR2. Low latency
Connection and startup delay should be minimal.

## NFR3. Reliability
The system shall provide stable performance with fallback options.

## NFR4. Cross-platform compatibility
Supports Windows, Mac, iOS, and Android.

## NFR5. Maintainability
Easy to maintain and update by staff.

## NFR6. Simple administration
Minimal training required.

## NFR7. Affordability
Solution should fit within a low-thousands budget.

## NFR8. Visual quality
Display should be high-resolution and professional.

## NFR9. Branding consistency
UI should align with CBRIN branding.

## NFR10. Network suitability
Works well in existing Wi-Fi conditions.

## NFR11. Scalability
Supports future expansion (e.g., booking integration, AV presets).

## NFR12. Stakeholder fit
Solution tailored to CBRIN’s workflow.

---

# Project Scope

- Design and implement software for a companion computer connected to the display  
- Account for external hardware (mini PC via HDMI)  
- Research suitable hardware options  

## Connection Mode

- Supports active presentation  
- Allows:
  - wireless sharing  
  - file upload  
  - HDMI fallback  
- Provides clear on-screen instructions  
- Minimises need for technical support  

## Screensaver Mode

- Activates when idle  
- Displays rotating content:
  - events  
  - highlights  
  - sponsor logos  
  - booking info  
  - branding  
- Includes admin interface for easy updates  

---

# Prioritisation

## Highest Priority
- Screen connection and sharing  
- Fast, reliable, low-confusion setup  

## Second Priority
- High-quality screensaver display  
- Easy content management  

## Stretch Goals
- Booking integration  
- AV presets  