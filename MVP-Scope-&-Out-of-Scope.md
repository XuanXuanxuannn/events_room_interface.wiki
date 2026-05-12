# MVP Scope and Out of Scope

This page defines what should be included in the MVP version of the CBRIN Event Space Smart Platform, and what should not be included in the initial version.

The purpose of this page is to keep the project scope clear and prevent the MVP from becoming too large or too complex.

---

## MVP Goal

The MVP should focus on the most important project goal:

> Help users connect to the event room display quickly, reliably, and with minimal confusion.

The MVP should also allow the display to provide value when it is not being used for active presentation by showing CBRIN-related billboard content.

In other words, the MVP should mainly support two states:

1. **Connection Mode**  
   Used when a presenter wants to connect and show content on the screen.

2. **Screensaver / Billboard Mode**  
   Used when no presenter is actively using the display.

---

## In Scope for MVP

The following features should be included in the MVP.

---

### 1. Connection Mode

Connection Mode is the highest-priority part of the MVP.

The system should allow users to place content on the LED display in simple and reliable ways.

The MVP should support:

- Wireless screen sharing
- Local file upload
- HDMI fallback
- Clear on-screen connection instructions
- One active presenter at a time

The goal is not to create a complex enterprise meeting-room system.  
The goal is to make presentation setup easier for normal room users.

---

### 2. Wireless Screen Sharing

The MVP should allow users to share content wirelessly from common personal devices, such as laptops and phones.

The system should aim to support common platforms where possible, including:

- Windows
- Mac
- iPhone
- Android

This is important because different presenters may bring different devices to the event room.

---

### 3. Local File Upload

The MVP should provide a simple local upload option.

Users should be able to upload presentation files through a simple web page or local application on the same network.

At minimum, the MVP should consider support for common presentation file types such as:

- PowerPoint
- PDF

This gives presenters another way to show content if wireless screen sharing is not suitable.

---

### 4. HDMI Fallback

The MVP should include HDMI as a backup connection method.

This is important because wireless sharing may not always work well due to device, network, or compatibility issues.

The HDMI fallback should be clearly explained on the screen so that users know what to do when wireless options are not suitable.

---

### 5. On-Screen Connection Guidance

The MVP should display simple and friendly instructions on the screen.

The instructions should explain:

- How to connect wirelessly
- How to upload a file
- How to use HDMI fallback
- What the user should do next

The instructions should be easy enough for first-time users to understand without staff help.

---

### 6. Screensaver / Billboard Mode

The MVP should include a Screensaver or Billboard Mode for when the display is not being actively used.

Instead of showing a blank or unused screen, the platform should display useful CBRIN-related content.

The billboard mode may include:

- Upcoming events
- Community highlights
- Partner or sponsor logos
- CBRIN branded visuals
- Short informational content
- Room or event information where available

This allows the screen to continue providing value even when no presentation is happening.

---

### 7. Billboard Content Rotation

The MVP should support automatic rotation of billboard content.

This means the screen should cycle through different content items on a timer.

The content rotation should feel smooth, clear, and professional.

---

### 8. Staff Content Update Tool

The MVP should include a simple way for CBRIN staff to update billboard content.

This could be a simple dashboard or content manager.

Staff should be able to update displayed content without coding knowledge.

The purpose is to make the platform maintainable after handover.

---

### 9. Companion Computer Deployment

The MVP should be designed to run on a dedicated companion computer or mini PC.

This is necessary because the LED display does not have its own built-in computer.

The companion computer should connect to the display through HDMI.

The project should also consider suitable hardware options based on:

- Performance
- Wireless capability
- Reliability
- Cost

---

## MVP User Stories

The following user stories are the main stories that should be supported in the MVP.

| ID | User Type | User Story Summary | Priority |
|---|---|---|---|
| US1 | Room user / Presenter | Connect to the display quickly | High |
| US2 | Room user / Presenter | Share screen wirelessly | High |
| US3 | Room user / Presenter | Upload presentation files locally | High |
| US4 | Room user / Presenter | Use HDMI as a backup | High |
| US5 | First-time room user | Understand what to do from the screen | High |
| US6 | Room user / Presenter | Switch between presentation and idle display states | Medium |
| US7 | Visitor / Event attendee | See useful CBRIN information when the screen is idle | Medium |
| US8 | CBRIN staff | Update billboard content without coding | High |
| US9 | Project team member | Run the platform on a companion computer | High |

---

## Not in Scope for MVP

The following features are not part of the MVP.

These features may be considered for future versions, but they should not be required for the first working version of the platform.

---

### 1. Full Room Booking System

The MVP should not become a full room booking platform.

The system may display booking or event information if it can be retrieved from an existing booking system or API, but it should not implement full booking workflows.

Not included in MVP:

- Creating new bookings
- Editing bookings
- Cancelling bookings
- Managing room availability
- Replacing the existing booking system

Booking-related features should be treated as stretch goals or future improvements.

---

### 2. Room Layout Selection

The MVP does not need to support room layout selection.

For example, the system does not need to allow staff or users to choose different physical room setups through the platform.

This may be useful in the future, but it is not necessary for the first version.

---

### 3. AV Sound Presets

The MVP does not need to control sound or AV presets.

Not included in MVP:

- Audio preset switching
- Microphone setup control
- Speaker configuration
- Lighting or AV scene presets

The first version should focus on screen connection and display content rather than full AV room control.

---

### 4. Simultaneous Multi-Presenter Sharing

The MVP should not support multiple active presenters at the same time.

Only one active connected or presenting device should be supported in the initial version.

This keeps the system simpler and reduces confusion during presentation setup.

---

### 5. Complex Login or Access Control

The MVP should not include a heavy login or access-control system for normal room users.

The system should remain simple and open for routine use.

Not included in MVP:

- Complex user accounts
- Role-based permission systems for presenters
- Heavy admin approval before presenting
- Enterprise-level access management

The staff content update tool may still need basic protection, but normal presentation use should remain lightweight.

---

### 6. Full Enterprise Meeting-Room Management

The MVP should not try to copy a complete enterprise meeting-room management product.

The system should be tailored to CBRIN’s actual event-space workflow.

The goal is to build a simple, low-cost, customisable platform, not a complex all-in-one meeting-room system.

---

## Future Extension Ideas

The following features could be considered after the MVP is completed:

- Deeper booking system integration
- Interactive booking display
- Room layout selection
- AV sound presets
- More advanced content scheduling
- Multi-presenter support
- More detailed staff dashboard features
- Remote content management
- Analytics for screen usage or content display

These ideas should only be considered after the core MVP is working reliably.

---

## Summary

The MVP should focus on:

- Quick and reliable presentation setup
- Simple connection instructions
- Wireless sharing
- Local file upload
- HDMI fallback
- Useful billboard display when idle
- Staff-updatable billboard content
- Companion computer deployment

The MVP should not focus on:

- Full room booking workflows
- Complex access control
- AV preset control
- Room layout management
- Multi-presenter presentation control
- Generic enterprise meeting-room complexity

The main principle is:

> Build a simple and reliable display platform first, then extend it later if needed.