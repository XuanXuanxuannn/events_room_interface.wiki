# Team Reflection — 24 September to 7 October 2026

## Overview

During the past two weeks, our project moved from mainly developing individual features toward integrating, testing, documenting, and presenting the system as a complete solution.

The main focus of the team was no longer simply adding more functionality. Instead, we concentrated on whether the existing components could work together reliably as an end-to-end prototype. This included the presenter interface, billboard interface, backend, database, Raspberry Pi, and event-room display.

The recent team meetings also reflected this shift. Discussions increasingly focused on system integration, practical room behaviour, fallback options, testing, documentation, and how to communicate the project clearly for the final Showcase.

---

## Progress During the Two Weeks

### System Integration

One of the most important areas of progress was integrating the different parts of the platform.

Earlier in the project, the frontend, backend, database, and display-related components could be developed and checked separately. During these two weeks, the team focused more on how these components behaved together.

The overall system flow became clearer:

**Presenter Device → Web Platform → Backend + Database → Raspberry Pi → Event Room Display**

This helped the team identify that successful implementation of individual components was not enough. The system also needed to maintain consistent state and provide clear behaviour when moving between Presentation Mode and Billboard Mode.

A key learning from this stage was that integration introduces issues that may not appear during isolated development. Networking, display state, device behaviour, and user feedback all become more important when the system is tested as a complete workflow.

---

## Raspberry Pi and Event-Room Testing

The Raspberry Pi continued to be an important part of moving the prototype closer to the intended event-room environment.

The team used room-based testing to better understand how the software would behave when connected to dedicated hardware and a physical display.

This testing encouraged us to think about questions such as:

- whether the Raspberry Pi could reliably act as the dedicated room device;
- whether the correct system state was shown on the display;
- whether Presentation Mode and Billboard Mode behaved as expected;
- whether connection instructions were understandable for presenters;
- and whether a clear fallback remained available when the preferred presentation method could not be used.

This was useful because it moved testing beyond the development environment and closer to the real context in which the platform is intended to operate.

It also reinforced an important principle for the project: although the internal system contains several technical components, the presenter-facing experience should remain simple.

---

## Reflection on Recent Team Meetings

The recent meeting discussions helped the team focus on the difference between technical complexity and user experience.

Internally, the system includes several components and state transitions. However, from the presenter's perspective, the interaction should remain straightforward.

The presenter should mainly need to understand:

- whether the room is ready;
- how to connect;
- what the current connection status is;
- and what alternative option is available if the preferred method does not work.

This led us to continue prioritising clarity rather than introducing unnecessary additional features.

The meetings also reinforced the importance of the two main system modes.

### Presentation Mode

The priority remained reducing setup friction for presenters by providing clear connection information, status information, and fallback options.

### Billboard Mode

When no presentation is active, the room display should still provide value through CBRIN branding, event information, and promotional content.

The team therefore continued to view these two modes not as separate products, but as two experiences provided by the same event-room platform.

Stakeholder feedback and discussion also helped keep the project aligned with practical CBRIN needs rather than expanding the scope unnecessarily.

---

## Testing and Unit Testing Reflection

Testing also became more important during this stage of the project.

Most of our testing so far has focused on integration, manual checking, and behaviour in the event-room environment. We also began doing a limited amount of unit testing, although this part of the project is still relatively small.

For organising our thinking about testing, we referred to the **Smartsheet Basic Agile Testing Template**.

The most useful structure for our project is:

| Field | Purpose |
|---|---|
| Test Case / Test No. | Identify the test |
| Description | Describe the behaviour being checked |
| Expected Result | Define what should happen |
| Actual Result | Record what actually happened |
| Pass / Fail | Show the result clearly |
| Tester Comments | Record issues or observations |

This structure is useful because it makes testing more explicit. Instead of only saying that a function was tested, the team can record what behaviour was expected and whether the implementation actually produced that result.

For unit testing, this is particularly relevant to backend and database behaviour, such as data creation, retrieval, session state, and other predictable operations.

However, the amount of unit testing completed during this period was limited, so we do not consider the current automated test coverage comprehensive.

The main reflection from this work is that testing should become more structured and should ideally be introduced earlier alongside implementation rather than mainly toward the end of development.

---

## What Went Well

Several aspects of the project progressed well during these two weeks.

The different technical components became more connected, allowing the team to think about the system as an end-to-end prototype rather than a collection of independent features.

Testing with the Raspberry Pi and in a more realistic room environment also provided more useful feedback than development-only testing.

The project scope remained focused on the main user needs:

- simple presenting;
- clear fallback options;
- useful idle-screen content;
- straightforward staff management;
- and practical room hardware integration.

The team also improved the way the project was documented and described. This became particularly important as we prepared for the final Showcase.

---

## What Could Be Improved

The main area for improvement is testing coverage and consistency.

While manual and integration testing have provided useful information, the team could benefit from more automated tests around important backend and database behaviour.

Testing should also be documented more consistently. Recording expected results and actual results would make it easier to understand whether a feature has really been verified and would make regression testing easier after future changes.

Another improvement would be to test more failure and fallback scenarios.

A successful connection is only one part of the user experience. The platform should also behave clearly when a connection fails, when state becomes inconsistent, or when the preferred presentation method is unavailable.

The team also learned that integration and real-environment testing should ideally happen continuously rather than being concentrated near the end of the project.

---

## Documentation and Poster Preparation

The team also spent some time preparing the final poster and organising the information needed for the project pitch.

Poster production was not the main technical activity during these two weeks, but it was useful for reviewing the project as a whole.

To create the poster, the team had to reduce the project into its most important elements:

- the problem;
- project goals;
- stakeholders and users;
- Presentation Mode and Billboard Mode;
- system architecture;
- project activities;
- outcomes;
- and impact.

This process helped us identify where some descriptions needed to be more accurate.

For example, the Raspberry Pi work is better described as **prototype deployment and room-based testing** rather than suggesting that the system has already reached a complete production deployment.

The poster work therefore also became a useful exercise in communicating the project honestly and clearly.

---

## Key Team Learning

The most important lesson from these two weeks is that developing a prototype and validating a prototype are different stages of the project.

Implementation answers:

**“Can we build this functionality?”**

Integration and testing answer:

**“Does this functionality work correctly with the rest of the system in the environment where it is intended to be used?”**

The team also learned that technical complexity should remain behind the interface wherever possible.

Even though the platform includes frontend, backend, database, Raspberry Pi, networking, and display components, the user experience should still feel simple.

Another important learning is that testing becomes more valuable when it is clearly documented. Recording the expected result, actual result, and pass/fail status makes testing easier to understand and repeat.

Finally, the final documentation and poster preparation reminded us that technical communication needs to be adapted to its audience. Detailed implementation information is useful for developers, while stakeholders and Showcase visitors need a clear explanation of:

**Problem → Solution → Evidence → Impact**

---

## Next Steps

For the next stage, the team plans to:

1. Continue testing the integrated prototype in the event-room environment.
2. Verify the complete presenter-to-display workflow.
3. Expand unit testing for important backend and database behaviour.
4. Record important tests using a consistent expected-result / actual-result / pass-fail structure.
5. Test more fallback and failure scenarios.
6. Continue refining documentation so that it accurately reflects the implemented system.
7. Finalise the poster and pitch for the Showcase.
8. Ensure that the final demonstration clearly communicates both the working prototype and its practical value to CBRIN.

---

## Reference

**Smartsheet — Basic Agile Testing Template**

Used as a reference for lightweight Agile test documentation, particularly the use of test descriptions, expected results, actual results, pass/fail status, tester information, and comments.