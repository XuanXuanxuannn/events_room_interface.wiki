# Reflection — 24 September to 7 October 2026

## Overview

During the past two weeks, the project moved further from implementation toward integration, testing, documentation, and final project presentation. My main focus was on supporting the database and system integration work, reviewing the behaviour of the prototype in a more realistic environment, improving project documentation, and contributing to the preparation of the final poster and pitch.

A key change in my thinking during this period was that the project was no longer mainly about adding new functionality. The more important question became whether the existing system could work reliably as one complete workflow. This included the presenter interface, backend and database state, Raspberry Pi, and the event-room display.

## Progress and Contribution

### System Integration and Real-Environment Testing

One of the most important areas of work during this period was connecting the software prototype more closely with the Raspberry Pi and the event-room environment.

Earlier in the project, individual components could be developed and checked separately. However, integration made it clearer that a working feature in isolation does not necessarily mean that the whole system will behave correctly in the real room.

Testing the system in a more realistic environment helped us think about practical issues such as:

- whether the Raspberry Pi could operate reliably as the dedicated room device;
- whether the system state was correctly reflected on the display;
- whether presenter and billboard modes behaved as expected;
- whether networking and connection behaviour remained understandable for users;
- and whether there was a clear fallback when the preferred presentation method was unavailable.

This work reinforced the importance of testing the complete user journey rather than only individual software components.

## Unit Testing Reflection

I also spent some time considering and carrying out a limited amount of unit testing. This was not a large testing phase, so the current unit test coverage should not be considered comprehensive.

For the testing structure, I referred to the **Smartsheet Basic Agile Testing Template**. The most useful idea from the template was to treat each test as a clearly documented case rather than simply checking whether some code runs.

For our project, the most relevant fields were:

| Field | Purpose |
|---|---|
| Test Case / ID | Identify the test clearly |
| Description | Explain what behaviour is being tested |
| Expected Result | Define what should happen before running the test |
| Actual Result | Record what actually happened |
| Pass / Fail | Give a clear test status |
| Tester Comments | Record issues or observations |

Some fields in the original template, such as browser and browser version, are more useful for interface testing than for Python `unittest` tests. For backend or database unit tests, the expected result, actual result, pass/fail status, and comments are more valuable.

The main lesson from this work was that automated testing is not only about increasing the number of test cases. A smaller number of well-defined tests can still provide useful confidence if they clearly describe the behaviour being verified.

In future work, I would expand the unit tests around database operations and important state changes, while keeping test data isolated so that one test does not affect another.

## Reflection on Meetings and Team Discussion

The recent meetings were useful because the discussions increasingly focused on how the different parts of the project worked together rather than on isolated features.

A recurring theme was keeping the system simple from the presenter's perspective. Even when the internal architecture involves the web platform, backend, database, Raspberry Pi, and display hardware, the user should not need to understand that complexity.

The discussions also reinforced the importance of clear system feedback. A presenter should be able to understand whether the system is ready, what connection option is available, and what to do if the preferred method does not work.

This helped me understand that technical success and user experience are closely connected. A technically working system can still be difficult to use if its current state or next action is unclear.

Stakeholder feedback also remained important during this stage. Rather than adding unnecessary functionality, the focus remained on the main CBRIN use cases: simple presenting, useful billboard content, straightforward staff management, and a practical room setup.

## Documentation and Poster Preparation

A smaller part of the last two weeks was spent preparing the project poster and organising the information required for the final presentation.

The poster work was useful because it forced us to reduce the project into its most important ideas: the problem, project goals, users, two system modes, architecture, implementation activities, outcomes, and impact.

One useful lesson was the importance of describing the project accurately. For example, it is better to describe the Raspberry Pi work as a **prototype deployment and room-based testing** rather than suggesting that the system is already a finished production deployment.

The poster also showed that technical communication needs a different level of detail from technical documentation. Documentation can explain implementation details, while the poster must communicate the value and main system workflow very quickly.

## What Went Well

- The project progressed from separate components toward an end-to-end prototype.
- Raspberry Pi and room-based testing provided more realistic feedback than development-only testing.
- The project goals remained focused on the real presenter and CBRIN staff experience.
- Documentation became more aligned with what was actually implemented.
- The final poster preparation helped clarify the main project story and outcomes.
- Initial unit testing introduced a more structured way of thinking about expected and actual system behaviour.

## What Could Be Improved

The biggest area for improvement is testing coverage.

Most of the testing so far has been focused on integration and manually checking the working prototype. This is useful for validating the full system, but more automated unit tests would make future changes safer.

Testing should also be documented more consistently. Instead of relying on informal checks, important behaviours should have a clear expected result, actual result, pass/fail status, and short explanation when a test fails.

Another improvement would be to begin this structured testing earlier in the development process. Adding tests near the end of the project is useful, but introducing them alongside new functionality would make regression problems easier to detect.

## Key Learning

The main lesson from these two weeks is that building a prototype and proving that the prototype works are different tasks.

Implementation creates functionality, but integration and testing reveal whether those functions work together in the environment they were designed for.

I also learned that good testing needs both technical execution and clear documentation. A passing test is more useful when the team understands what was tested, what result was expected, and why the result matters.

Finally, the poster and final documentation work showed me the importance of communicating technical work at different levels. Developers need implementation detail, while stakeholders and Showcase visitors need a clear explanation of the problem, solution, evidence, and impact.

## Next Steps

For the next stage, I plan to:

1. Continue testing the integrated prototype in the event-room environment.
2. Add more focused unit tests for important backend and database behaviour.
3. Record important tests using a consistent expected-result / actual-result / pass-fail structure.
4. Review fallback and failure scenarios rather than testing only successful workflows.
5. Finalise project documentation and ensure that it accurately reflects the implemented system.
6. Complete the poster and pitch while keeping the focus on the working prototype and its value to CBRIN.

## Reference

Smartsheet, **Basic Agile Testing Template**, used as a reference for structuring lightweight test documentation.