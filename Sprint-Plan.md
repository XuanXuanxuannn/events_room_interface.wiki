# Development Roadmap and Sprint Plan

This page describes the planned sprint structure for the CBRIN Event Space Smart Platform.  
The project is divided into six sprints, moving from proposal and feasibility research to final integration, testing, handover, and presentation.

---

## Overall Milestone Path

| Sprint | Focus | Main Outcome |
|---|---|---|
| Sprint 1 | Proposal, research, and initial demo | Project direction, requirements, initial UI concept |
| Sprint 2 | Architecture and core connection setup | Technical baseline and early connection demo |
| Sprint 3 | Minimal viable connection prototype | Basic working screen-connection prototype |
| Sprint 4 | Expanded presentation workflow and file upload | Improved presentation workflow and file upload exploration |
| Sprint 5 | Idle billboard mode and staff interface | Billboard mode and staff content-management prototype |
| Sprint 6 | Integration, testing, handover, and final presentation | Final integrated prototype and project delivery |

---

## Sprint 1: Proposal, Feasibility, and Initial Demo

### Milestone

Sprint 1 Proposal Draft

### Goal

Establish the project direction by clarifying the scope, identifying requirements, comparing hardware and software options, and producing an initial front-end concept.

### Main Tasks

- Review the client brief and meeting notes
- Define project scope, problem statement, and vision
- Define functional and non-functional requirements
- Create personas, scenarios, and user stories
- Compare companion hardware options such as Raspberry Pi and mini PC
- Compare software approaches such as website vs application
- Create a sample website/demo showing the proposed final interface direction
- Draft the Sprint 1 proposal
- Create the initial risk register

### Deliverables

- Sprint 1 proposal
- Hardware recommendation draft
- Software/platform recommendation draft
- Initial UI demo/mock-up
- Requirements and scope summary
- Risk register

---

## Sprint 2: Core Setup and Early Connection Demo

### Milestone

Technical baseline and early connection demo

### Goal

Set up the technical foundation and produce an early working draft of the core screen-connection flow, so the project can move into implementation earlier.

### Main Tasks

- Finalise the preferred hardware and software approach
- Decide the core technology stack and development environment
- Set up the repository structure and basic development workflow
- Build the first draft of the connection-mode interface
- Implement a basic screen UI with presenter instructions
- Prototype the simplest workable connection flow or simulated connection flow
- Investigate and sketch the HDMI fallback path
- Test the early connection flow internally
- Identify what is required to turn the draft into a working Sprint 3 prototype

### Deliverables

- Technical baseline for implementation
- Repository and project setup
- Draft connection-mode UI
- Early connection demo or simulated workflow demo
- Refined Sprint 3 build scope

---

## Sprint 3: Minimal Viable Connection Prototype

### Milestone

Working basic screen-connection prototype

### Goal

Turn the Sprint 2 draft/demo into a working minimum viable prototype that demonstrates the most essential screen-connection function.

### Main Tasks

- Refine and complete the connection-mode interface
- Implement a more stable version of the core connection workflow
- Implement clear HDMI fallback guidance
- Handle the most basic connection-state changes
- Test the main presenter journey from start to successful connection
- Fix major usability issues found in Sprint 2 feedback
- Prepare a simple demonstration of the MVP connection flow

### Deliverables

- Working basic screen-connection prototype
- Tested presenter connection journey
- HDMI fallback guidance flow

---

## Sprint 4: Expanded Presentation Workflow and File Upload

### Milestone

Extended presentation interaction prototype

### Goal

Build on the basic connection prototype by improving the presentation workflow and exploring additional content-sharing options such as file upload.

### Main Tasks

- Improve the connection workflow for better usability and reliability
- Design and implement basic presentation-state handling
- Investigate and prototype local file upload if feasible
- Define how uploaded files would be displayed or handed off in the system
- Improve transition logic around connected and disconnected states
- Test additional presenter scenarios and edge cases
- Gather feedback on whether file upload should remain in scope or be limited

### Deliverables

- Improved connection prototype
- Initial presentation workflow logic
- File upload prototype or feasibility note
- Updated user-flow testing summary

---

## Sprint 5: Idle Billboard Mode and Staff Interface

### Milestone

Working billboard and content-management prototype

### Goal

Develop the second major system mode: the idle billboard display, along with a simple staff-facing interface for updating content.

### Main Tasks

- Build billboard/screensaver mode
- Implement rotating content display
- Design and develop a simple staff interface or admin dashboard
- Support updating billboard items such as event slides, logos, and highlights
- Implement content preview or save/update behaviour
- Connect billboard mode with the broader system state logic
- Ensure the system can return to idle mode after disconnection or inactivity
- Test the staff content-management workflow

### Deliverables

- Working billboard mode prototype
- Staff dashboard/content-management interface
- Automatic return-to-idle workflow
- Tested staff update flow

---

## Sprint 6: Integration, Testing, Evaluation, and Final Delivery

### Milestone

Final integrated prototype and project handover

### Goal

Integrate the developed components, validate the system against project objectives, and prepare the final project submission and demonstration.

### Main Tasks

- Integrate connection mode, presentation workflow, and billboard mode into one system
- Refine mode-switching logic across the full prototype
- Improve UI consistency, reliability, and branding
- Conduct end-to-end testing against key user scenarios
- Evaluate the system against project objectives and success criteria
- Fix major defects and improve usability
- Finalise documentation for architecture, setup, and limitations
- Prepare final presentation/demo
- Prepare final report and handover summary
- Summarise recommendations for future development beyond the MVP

### Deliverables

- Final integrated prototype/demo
- Testing and evaluation summary
- Final report/documentation
- Presentation/demo materials
- Handover and future-work recommendations

---

# Sprint Dependency Summary

The sprint plan is structured so that each sprint builds on the previous one.

| Stage | Dependency |
|---|---|
| Sprint 1 | Defines scope, requirements, user needs, and feasibility direction |
| Sprint 2 | Uses Sprint 1 decisions to set up the technical baseline |
| Sprint 3 | Turns the early connection demo into a basic working prototype |
| Sprint 4 | Expands the prototype with presentation workflow and file upload exploration |
| Sprint 5 | Adds the second major system mode: billboard mode and staff content management |
| Sprint 6 | Integrates, tests, evaluates, and prepares final delivery |

---

# MVP Alignment

The sprint plan supports the MVP scope by prioritising the core presentation connection workflow first.

The most important MVP-related work happens in:

- **Sprint 2:** technical baseline and early connection demo
- **Sprint 3:** basic working screen-connection prototype
- **Sprint 4:** expanded presentation workflow and file upload exploration
- **Sprint 5:** billboard mode and staff content-management prototype
- **Sprint 6:** final integration and testing

This means the project first focuses on making the screen usable for presentation, then adds the idle billboard value, and finally integrates everything into one final prototype.

---

# Notes

Booking integration, AV presets, and other advanced room-management features should remain future extension items unless there is enough time after the core MVP is working reliably.