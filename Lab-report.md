Software Engineering Laboratory Report

Title: Summary of Challenges Encountered During Laboratory Exercises

Course: Software Engineering Laboratory

Student: Abubeker Musbah

Introduction

The laboratory exercises provided hands-on practice with distributed version control, Software Development Life Cycle (SDLC) planning, UML modeling, code linting, and Agile sprint workflows[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span). Across the sessions, the work covered initializing and synchronizing Git repositories, collaborating through branches and pull requests, designing system diagrams, refactoring JavaScript with ESLint, and structuring backlog items for mock sprints[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span).

Challenges Encountered

During the completion of the laboratory exercises, several challenges arose:

* **Git Branching and Merge Conflicts:** Coordinating edits to `README.md` across `main` and `feature-add-content` introduced overlapping changes, requiring careful status checks, conflict markers, and branch synchronization before merging[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span).
* **Repository Folder Structure:** Because the web interface does not provide a standalone "New folder" action, grouping the Use Case, Class, and Activity diagrams under `UML files/` required path-based creation and verifying that commits landed on the intended branch[span_11](start_span)[span_11](end_span).
* **UML Diagram Modeling:** Translating system requirements into accurate actors, associations, multiplicities (`1` to `0..*`), class members, and decision/error flows took multiple layout passes to keep each diagram readable[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span).
* **ESLint Setup and Reference Errors:** Configuring linter rules and inspecting style warnings exposed formatting inconsistencies, while the lab manual's sample "fixed" snippet contained a broken string literal (`"Hello, + name);`) that had to be corrected manually[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span).
* **SDLC Scope Alignment:** Connecting high-level project planning and requirements to concrete UML artifacts and code-quality checks required keeping terminology consistent across documentation and diagrams[span_19](start_span)[span_19](end_span)[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span).
* **Agile Backlog and Estimation:** Breaking user stories into actionable tasks, estimating effort, and maintaining clear board columns (`Backlog`, `To Do`, `In Progress`, `Done`) demanded clear acceptance boundaries[span_22](start_span)[span_22](end_span)[span_23](start_span)[span_23](end_span).

Solutions and Lessons Learned

These issues were resolved by verifying branch states prior to commits, using explicit directory paths for diagram assets, validating diagram relationships against the lab scenarios, and manually reviewing linter output rather than trusting unverified examples[span_24](start_span)[span_24](end_span)[span_25](start_span)[span_25](end_span)[span_26](start_span)[span_26](end_span).

The exercises reinforced practical habits around commit hygiene, structured documentation, defensive code review, and traceable design artifacts.

Conclusion

Overall, the laboratory exercises turned core software engineering concepts into repeatable engineering workflows. Navigating merge conflicts, modeling constraints, and tooling quirks improved technical judgment and made collaborative repository maintenance far more reliable.

