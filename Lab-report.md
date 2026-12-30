**Software Engineering Laboratory Report**

**Title**: Summary of Challenges Encountered During Laboratory Exercises

**Course**: Software Engineering Laboratory

**Student**: Abubeker Musbah

**Introduction**

The laboratory exercises provided hands-on practice with distributed version control, Software Development Life Cycle (SDLC) planning, UML modeling, code linting, and Agile sprint workflows. Across the sessions, the work covered initializing and synchronizing Git repositories, collaborating through branches and pull requests, designing system diagrams, refactoring JavaScript with ESLint, and structuring backlog items for mock sprints.

**Challenges Encountered**

During the completion of the laboratory exercises, several challenges arose:

* **Git Branching and Merge Conflicts:** Coordinating edits to `README.md` across `main` and `feature-add-content` introduced overlapping changes, requiring careful status checks, conflict markers, and branch synchronization before merging.
* **Repository Folder Structure:** Because the web interface does not provide a standalone "New folder" action, grouping the Use Case, Class, and Activity diagrams under `UML files/` required path-based creation and verifying that commits landed on the intended branch.
* **UML Diagram Modeling:** Translating system requirements into accurate actors, associations, multiplicities (`1` to `0..*`), class members, and decision/error flows took multiple layout passes to keep each diagram readable.
* **ESLint Setup and Reference Errors:** Configuring linter rules and inspecting style warnings exposed formatting inconsistencies, while the lab manual's sample "fixed" snippet contained a broken string literal (`"Hello, + name);`) that had to be corrected manually.
* **SDLC Scope Alignment:** Connecting high-level project planning and requirements to concrete UML artifacts and code-quality checks required keeping terminology consistent across documentation and diagrams.
* **Agile Backlog and Estimation:** Breaking user stories into actionable tasks, estimating effort, and maintaining clear board columns (`Backlog`, `To Do`, `In Progress`, `Done`) demanded clear acceptance boundaries.


**Solutions and Lessons Learned**

These issues were resolved by verifying branch states prior to commits, using explicit directory paths for diagram assets, validating diagram relationships against the lab scenarios, and manually reviewing linter output rather than trusting unverified examples.

The exercises reinforced practical habits around commit hygiene, structured documentation, defensive code review, and traceable design artifacts.

**Conclusion**

Overall, the laboratory exercises turned core software engineering concepts into repeatable engineering workflows. Navigating merge conflicts, modeling constraints, and tooling quirks improved technical judgment and made collaborative repository maintenance far more reliable.

