# Project Reflection

Building this events application showed me that effective AI-assisted development depends on clear requirements, shared contracts, and human judgment. Defining acceptance criteria before implementation helped keep the work focused on event discovery, registration, and basic administration.

Separating architecture, backend, frontend, and independent QA responsibilities made ownership clearer. An agreed route and data contract allowed backend and frontend work to progress in parallel, while handoffs made decisions and verification easier to trace. The tradeoff was coordination overhead: detailed artifacts supported accountability but required careful maintenance.

The project also reinforced the importance of testing beyond the happy path. Duplicate registrations needed database protection as well as validation, event times needed explicit timezone handling, and attendee information needed clear privacy boundaries. The recorded QA results covered all 18 acceptance criteria, and the human-reported full suite passed 63 tests.

My main takeaway is that passing checks supports a decision; it does not replace one. The deliberately unauthenticated admin area remains a POC limitation, and merge and deployment still require human approval. In future work, I will add custom skills to guide recurring tasks and make handoffs shorter and easier to maintain. I also should have checked the run logs earlier, because token usage was not recorded. Going forward, I will verify usage tracking at the start of each run and review the logs throughout development.
