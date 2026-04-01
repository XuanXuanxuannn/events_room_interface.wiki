Functional requirements
These describe what the system must do, in terms of input, output, interface, response to events, and clear/precise behavior.
FR1. Dual-mode operation
The system shall operate in two modes:
Connection Mode for active presentation use.
Screensaver/Billboard Mode when the screen is not being used.
FR2. Wireless sharing
The system shall allow a user to connect and share content wirelessly from commonly used personal devices such as laptops and phones. The brief explicitly expects cross-platform support similar to AirPlay/ScreenShare-style workflows.
FR3. Local-network file upload
The system shall allow a user to upload presentation files through a simple web page or app on the local network. At minimum, the brief identifies PowerPoint and PDF as required examples.
FR4. HDMI fallback
The system shall support an HDMI-based fallback connection path when wireless sharing is unavailable or unsuitable.
FR5. On-screen connection guidance
The system shall display clear, friendly, easy-to-follow instructions for each available connection option so that users can connect with minimal confusion.
FR6. Automatic mode switching
The system shall detect when a user is trying to connect and switch from Screensaver/Billboard Mode to Connection Mode automatically. When the screen is no longer being actively used, it shall return to Screensaver/Billboard Mode.
FR7. Billboard content display
In Screensaver/Billboard Mode, the system shall display rotating CBRIN content, including:
upcoming events
community highlights / facts
partner and sponsor logos
current or upcoming room booking information
branded visuals.
FR8. Content rotation
The billboard shall rotate through content items automatically on a timer.
FR9. Booking information integration
The system shall display “what is booked in this room today” and related upcoming event information by retrieving it from an existing booking system/API, rather than implementing a standalone booking platform in the core version. This is consistent with the brief’s “stretch goal” positioning of booking features and your client clarification that booking is separate.
FR10. Staff content update dashboard
The system shall provide a simple dashboard or content manager that allows CBRIN staff to update billboard content without coding.
FR11. Simple/open access model
The system shall support an open and simple usage model with minimal or no login/access-control barriers for routine use, consistent with the client preference for no heavy admin control.
FR12. Single active presenter
The system shall support one active connected/presenting device at a time in the initial version, since the client indicated no need for simultaneous multi-user connection.
FR13. Companion device deployment
The system shall run on a dedicated companion computer / mini PC connected to the event-room LED display via HDMI.
FR14. Hardware recommendation
The project shall include research and recommendation of a suitable companion computer option, balancing performance, wireless capability, reliability, and cost.
FR15. Stretch-goal exclusion from MVP
The initial core system shall not depend on implementing full room booking workflows, layout selection, or AV sound presets, because those are identified as stretch goals rather than top-priority scope. 

Non-functional requirements
These describe the quality with which the system delivers its functionality. The course slides emphasise that non-functional requirements can be critical because a low-quality system may be unusable even if the features exist.
NFR1. Usability
The system shall be simple enough for room users to understand without staff assistance in normal cases. The client brief explicitly aims for “minimal effort” and “zero confusion.”
NFR2. Low latency
Connection and presentation startup delay shall be as low as possible, because the client identified low delay as important and the brief says the experience should feel close to instant.
NFR3. Reliability
The system shall allow users to get content on screen quickly and reliably, and shall provide a smooth fallback path when wireless sharing does not work.
NFR4. Cross-platform compatibility
The system should support common user devices, especially Windows, Mac, iPhone, and Android, because the brief explicitly lists device support as an important consideration.
NFR5. Maintainability
The system shall be easy for CBRIN staff to maintain and update after handover, especially for billboard content management. The brief asks for a CBRIN-owned, customisable platform that can be shaped and grown over time.
NFR6. Simplicity of administration
Administrative interaction shall remain lightweight, with minimal training required and no need for complex access-control workflows, consistent with the client preference for a simple/open dashboard.
NFR7. Affordability
The recommended hardware/software solution shall fit within a low-thousands-level budget and balance cost against performance and reliability. The brief explicitly asks the team to consider cost in selecting the companion computer.
NFR8. Visual quality
The billboard mode shall appear polished and professional, and content shall display at full resolution.
NFR9. Branding consistency
The screen UI and billboard visuals should align with CBRIN’s branding or existing website style/template where practical.
NFR10. Network suitability
The system shall operate effectively in the room’s Wi-Fi/wireless environment and account for the presence of a wireless adapter.
NFR11. Scalability for future extension
The architecture should allow future extension for stretch goals such as deeper booking interaction or AV presets, even though those are not part of the initial MVP. This follows the client desire for a platform CBRIN can continue shaping over time.
NFR12. Stakeholder fit
The proposed solution shall be tailored to CBRIN’s actual event-space workflow rather than reproducing generic enterprise meeting-room complexity. The brief explicitly contrasts the desired outcome with off-the-shelf products and emphasises customisation/ownership.
