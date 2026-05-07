# Database Reflection

## Things Done Well

One of the main successes during the database development process was establishing a clear and structured database design early in the project. The database schema was planned around the actual user scenarios and system modes discussed with the client, including billboard mode, presentation mode, uploaded files, and booking integration. This helped ensure that the database design remained aligned with the project requirements instead of becoming disconnected from the overall system goals.

Another positive aspect was building reusable database utility functions (`db_utils.py`) rather than relying on raw SQL queries throughout the project. This improved maintainability and created a cleaner separation between the database layer and the future backend API layer. It also made the database easier for teammates to use and reduced the risk of inconsistent database access.

The project also benefited from early testing using seed data and SQLite. Creating sample billboard content, booking events, and presentation sessions made it easier to validate the schema and understand how the data would flow through the system. This helped identify potential issues earlier before backend integration began.

In addition, documentation was handled relatively well. Database setup instructions, ER diagrams, and database design notes were prepared for the GitHub Wiki, which improved project organisation and made onboarding easier for other team members.

---

## Things That Need Improvement

One area that could be improved was project structure planning at the beginning. Initially, files were created directly in the root directory before a cleaner backend structure was established. This caused some confusion when reorganising files later into backend-related folders.

Another issue was environment and dependency management. There were several problems involving Python virtual environments, package installation, and incorrect interpreter paths on macOS. For example, conflicts between the system Python interpreter and the virtual environment caused repeated SQLAlchemy import issues. These problems slowed down development and highlighted the importance of setting up the development environment more carefully from the beginning.

Git and GitHub workflow management also required improvement. There were difficulties merging branches, handling remote repositories, and resolving merge states. This showed that version control practices and branch management should be planned earlier and communicated more clearly within the team.

Finally, some parts of the database design are still relatively MVP-focused and may need further refinement later. For example, uploaded file handling, session cleanup, and booking synchronisation logic are currently simplified and may require additional optimisation when backend integration and real deployment begin.

---

## Lessons Learned

This experience showed the importance of designing the database around real user workflows rather than only focusing on technical structure. Linking the schema to personas, scenarios, and system states made the database more practical and easier to extend.

Another key lesson was that database work is closely connected with backend development, project structure, and team collaboration. Even though the database layer was largely completed independently, successful integration still depends on clear coordination with backend APIs and frontend requirements.

The project also reinforced the importance of documentation, environment setup, and version control in software engineering projects. Technical implementation alone is not enough; maintainability and collaboration are equally important.

---

## Future Improvements

In future iterations, the database layer could be improved by:
- adding automatic cleanup for expired uploaded files
- improving booking synchronisation with external APIs
- introducing migration tools such as Alembic
- improving testing coverage
- adding role or permission support if multiple staff users are introduced
- optimising the schema after backend integration and real usage testing

Overall, the database implementation established a strong MVP foundation for the CBRIN event space platform and prepared the project for backend integration and future system expansion.