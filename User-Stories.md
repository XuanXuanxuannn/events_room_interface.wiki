This section describes the main user stories for the CBRIN Event Space Smart Platform.  
These user stories are based on the project vision, functional requirements, non-functional requirements, and project scope.

---

## User Story 1: Connect to the Display Quickly

**As a room user / presenter,**  
I want to connect my device to the event room display quickly,  
so that I can start my presentation without wasting time or needing staff help.

**Acceptance Criteria:**

- The system provides clear connection instructions on the screen.
- The user can see the available connection methods.
- The user can start presenting with minimal confusion.
- The system supports a quick and reliable presentation setup.

**Related Requirements:**

- FR1 Dual-mode operation
- FR2 Wireless sharing
- FR5 On-screen connection guidance
- NFR1 Usability
- NFR2 Low latency
- NFR3 Reliability

---

## User Story 2: Share Screen Wirelessly

**As a room user / presenter,**  
I want to share my screen wirelessly from my laptop or phone,  
so that I do not need to prepare cables or complicated setup before presenting.

**Acceptance Criteria:**

- The system supports wireless screen sharing.
- The system works with common personal devices such as laptops and phones.
- The system supports common platforms such as Windows, Mac, iPhone, and Android where possible.
- The wireless connection process is simple and easy to follow.

**Related Requirements:**

- FR2 Wireless sharing
- FR5 On-screen connection guidance
- NFR4 Cross-platform compatibility
- NFR10 Network suitability

---

## User Story 3: Upload Presentation Files Locally

**As a room user / presenter,**  
I want to upload my presentation file through a simple local web page or app,  
so that I can show my slides even if wireless screen sharing is not suitable.

**Acceptance Criteria:**

- The user can access a simple upload page or local app.
- The system supports common presentation file types such as PowerPoint and PDF.
- The uploaded file can be displayed on the room screen.
- The upload process should not require complex login or setup.

**Related Requirements:**

- FR3 Local-network file upload
- FR5 On-screen connection guidance
- FR11 Simple/open access model
- NFR1 Usability

---

## User Story 4: Use HDMI as a Backup

**As a room user / presenter,**  
I want to use HDMI as a backup connection option,  
so that I can still present if wireless sharing or file upload does not work.

**Acceptance Criteria:**

- The system provides HDMI as a fallback option.
- The on-screen instructions explain how to use the HDMI connection.
- The fallback path is easy to understand.
- The user can continue the presentation setup even when wireless options fail.

**Related Requirements:**

- FR4 HDMI fallback
- FR5 On-screen connection guidance
- NFR3 Reliability

---

## User Story 5: Understand What to Do from the Screen

**As a first-time room user,**  
I want the screen to show simple and friendly instructions,  
so that I can understand how to connect without asking staff for help.

**Acceptance Criteria:**

- The screen clearly shows available connection options.
- The instructions use simple language.
- The instructions are visually clear and easy to follow.
- The user can understand the basic steps without prior training.

**Related Requirements:**

- FR5 On-screen connection guidance
- NFR1 Usability
- NFR6 Simplicity of administration
- NFR12 Stakeholder fit

---

## User Story 6: Switch Automatically Between Modes

**As a room user / presenter,**  
I want the system to switch to presentation mode automatically when I connect,  
so that I do not need to manually change display modes.

**Acceptance Criteria:**

- The system can detect when a user is trying to connect.
- The system switches from Screensaver/Billboard Mode to Connection Mode.
- When the display is no longer being used, the system returns to Screensaver/Billboard Mode.
- The mode switching should feel smooth and not confusing.

**Related Requirements:**

- FR1 Dual-mode operation
- FR6 Automatic mode switching
- NFR1 Usability
- NFR3 Reliability

---

## User Story 7: Show Useful Information When Idle

**As a visitor or event attendee,**  
I want the idle screen to show useful CBRIN information,  
so that the display still provides value when no one is presenting.

**Acceptance Criteria:**

- The Screensaver/Billboard Mode displays CBRIN-related content.
- The content may include upcoming events, community highlights, facts, logos, booking information, and branded visuals.
- The displayed content rotates automatically.
- The screen looks polished and professional.

**Related Requirements:**

- FR7 Billboard content display
- FR8 Content rotation
- NFR8 Visual quality
- NFR9 Branding consistency

---

## User Story 8: View Room Booking Information

**As a visitor, event attendee, or room user,**  
I want to see what is booked in the room today,  
so that I can understand the current or upcoming use of the event space.

**Acceptance Criteria:**

- The system displays current or upcoming room booking information.
- The information is retrieved from an existing booking system or API.
- The system does not need to become a full booking platform in the core version.
- The booking information is clear and easy to read on the screen.

**Related Requirements:**

- FR7 Billboard content display
- FR9 Booking information integration
- FR15 Stretch-goal exclusion from MVP
- NFR11 Scalability for future extension

---

## User Story 9: Update Billboard Content Without Coding

**As a CBRIN staff member,**  
I want to update billboard content through a simple dashboard or content manager,  
so that I can change displayed information without needing technical knowledge.

**Acceptance Criteria:**

- Staff can update billboard content through an admin interface.
- Staff can add or change content such as event information, highlights, logos, and branded visuals.
- The update process does not require coding.
- The dashboard is simple and lightweight to use.

**Related Requirements:**

- FR10 Staff content update dashboard
- NFR5 Maintainability
- NFR6 Simplicity of administration
- NFR9 Branding consistency

---

## User Story 10: Maintain a Simple Open Usage Model

**As a room user / presenter,**  
I want to use the system without complicated login or access control,  
so that I can start presenting quickly and easily.

**Acceptance Criteria:**

- Routine use does not require heavy login steps.
- The system keeps the access model simple and open.
- The connection process remains fast.
- The system avoids unnecessary administration complexity.

**Related Requirements:**

- FR11 Simple/open access model
- NFR1 Usability
- NFR6 Simplicity of administration
- NFR12 Stakeholder fit

---

## User Story 11: Support One Active Presenter

**As a room user / presenter,**  
I want the system to support one active presenter at a time,  
so that the presentation process remains simple and avoids confusion.

**Acceptance Criteria:**

- Only one connected device presents content at a time in the initial version.
- The system avoids complex multi-user presentation control.
- The active presentation state is clear to the user.
- This keeps the MVP simple and aligned with the client’s needs.

**Related Requirements:**

- FR12 Single active presenter
- NFR1 Usability
- NFR12 Stakeholder fit

---

## User Story 12: Run on a Companion Computer

**As a project team member,**  
I want the platform to run on a dedicated companion computer connected to the LED display,  
so that the display can support smart platform functions even though it does not have a built-in computer.

**Acceptance Criteria:**

- The system is designed to run on a mini PC or companion computer.
- The companion computer connects to the LED display through HDMI.
- The team considers hardware performance, wireless capability, reliability, and cost.
- The selected hardware should support the project’s main functions.

**Related Requirements:**

- FR13 Companion device deployment
- FR14 Hardware recommendation
- NFR7 Affordability
- NFR10 Network suitability

---

## User Story 13: Keep the System Affordable

**As a CBRIN stakeholder,**  
I want the system to use a cost-effective hardware and software solution,  
so that the platform can be delivered within a reasonable budget.

**Acceptance Criteria:**

- The team researches suitable companion computer options.
- The recommendation balances cost, performance, wireless capability, and reliability.
- The solution avoids unnecessary enterprise-level complexity.
- The system remains suitable for CBRIN’s actual event space workflow.

**Related Requirements:**

- FR14 Hardware recommendation
- NFR7 Affordability
- NFR12 Stakeholder fit

---

## User Story 14: Allow Future Extension

**As a CBRIN stakeholder,**  
I want the system architecture to allow future improvements,  
so that extra features such as deeper booking interaction or AV presets can be added later if needed.

**Acceptance Criteria:**

- The MVP does not depend on stretch-goal features.
- The system design does not block future feature extension.
- Booking workflows, layout selection, and AV presets can remain optional future work.
- The core version focuses on screen connection and billboard display first.

**Related Requirements:**

- FR15 Stretch-goal exclusion from MVP
- NFR11 Scalability for future extension
- NFR12 Stakeholder fit

---

# User Story Summary Table

| ID | User Type | User Story Summary | Priority |
|---|---|---|---|
| US1 | Room user / Presenter | Connect to the display quickly | High |
| US2 | Room user / Presenter | Share screen wirelessly | High |
| US3 | Room user / Presenter | Upload presentation files locally | High |
| US4 | Room user / Presenter | Use HDMI as a backup | High |
| US5 | First-time room user | Understand what to do from the screen | High |
| US6 | Room user / Presenter | Switch automatically between modes | Medium |
| US7 | Visitor / Attendee | See useful CBRIN information when idle | Medium |
| US8 | Visitor / Room user | View room booking information | Medium / Stretch |
| US9 | CBRIN staff | Update billboard content without coding | High |
| US10 | Room user / Presenter | Use the system without complicated login | High |
| US11 | Room user / Presenter | Support one active presenter at a time | Medium |
| US12 | Project team member | Run the platform on a companion computer | High |
| US13 | CBRIN stakeholder | Keep the system affordable | Medium |
| US14 | CBRIN stakeholder | Allow future extension | Low / Future |