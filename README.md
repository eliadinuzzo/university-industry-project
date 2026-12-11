# Workforce Shift Scheduling Optimizer

A constraint-based workforce scheduling module developed as part of the **Organization and Business Management Challenge 2026** at the University of Trento, in collaboration with an industrial partner.

The project focused on the digitalization and automation of workforce shift planning, replacing a largely manual process based on spreadsheets and separate information sources with an integrated scheduling solution.

## Project Scope

The initial project scope, as defined by the industrial partner, was limited to the **Converting department**. The scheduling model was therefore designed and implemented specifically for this department.

## Project Context

The challenge concerned the automatic generation of employee shifts and workstation assignments in an industrial production environment.

The scheduling problem involved several operational requirements, including:

- Assigning qualified employees to appropriate workstations.
- Ensuring workstation coverage across shifts.
- Considering employee absences and availability.
- Respecting working-time and rest constraints.
- Preserving manually defined assignments.
- Balancing operational coverage and employee workload.

The overall platform was designed to support the planning process through a centralized database, an administrative interface and an optimization engine.

The implemented prototype was operational for the department covered by the initial project scope. Employee personal data used during development were artificially generated to protect privacy.

## My Contribution

I collaborated with another team member on the development of the Python scheduling and optimization component.

My contribution focused on the algorithmic side of the project, particularly:

- Designing and implementing scheduling constraints.
- Defining the decision variables used by the optimization model.
- Translating operational requirements into mathematical constraints.
- Defining weighted penalties to guide the optimization process.
- Contributing to the integration of the solver into the application workflow.

The objective was to develop a constraint-based model capable of generating valid schedules while optimizing operational preferences.

## Technical Approach

The optimization engine is based on **Google OR-Tools CP-SAT**, a constraint programming solver suitable for combinatorial scheduling problems.

The model uses Boolean decision variables to represent whether an employee is assigned to a specific workstation, shift and date.

Variables are created only for employee–workstation combinations allowed by the qualification data. This reduces the search space and excludes assignments that are not permitted by the available qualification information.

The model combines two categories of constraints.

### Hard Constraints

Hard constraints must always be satisfied for a schedule to be considered valid.

The implemented model includes:

| Constraint | Description |
|---|---|
| Daily shift limit | Each employee can be assigned to at most one shift per day. |
| Qualification requirements | Employees can only be assigned to workstations for which they are qualified. |
| Employee availability | Absent employees cannot receive assignments. |
| Manual assignments | Assignments defined by the administrator are preserved as fixed decisions. |
| Rest between shifts | A night shift prevents assignment to the morning shift on the following day. |
| Working schedule | The 5-2 schedule is configured for the Converting department. |
| Workstation capacity | Each workstation can have at most one assigned employee per shift and day. |

The model also contains logic for a 6-3 working schedule, although this configuration is not active in the inspected version of the project.

### Soft Constraints and Optimization Preferences

Soft constraints represent preferences rather than mandatory requirements. Their violations contribute penalties to the objective function.

The model considers:

| Preference | Description |
|---|---|
| Workstation coverage | Penalizes workstations left without an assigned employee. |
| Night shift fairness | Penalizes night shift assignments exceeding the calculated fair-share threshold. |
| Shift transitions | Penalizes selected transitions between consecutive shifts. |
| Consecutive night shifts | Penalizes overlapping sequences of three consecutive night shifts. |

Each penalty has a configurable weight. The solver minimizes the overall objective function, balancing the different scheduling preferences while satisfying the hard constraints.

## Project Architecture

The optimization module was integrated into a larger application composed of the following main components:

1. **Frontend:** React-based web interface.
2. **Backend:** FastAPI application responsible for handling scheduling requests.
3. **Optimization engine:** Python module using Google OR-Tools CP-SAT.
4. **Database:** SQLite, accessed through SQLAlchemy.

The Python scheduling workflow follows these main steps:

1. Load scheduling data from the database.
2. Build the CP-SAT optimization model.
3. Execute the solver.
4. Retrieve the resulting assignments.
5. Save the generated schedule to the database.

The main entry point is `run_scheduler()`, which coordinates data loading, model construction, optimization and result persistence.

## Technologies

**Optimization and backend**
- **Python** – Scheduling logic and optimization model.
- **Google OR-Tools (CP-SAT)** – Constraint programming and optimization.
- **FastAPI** – Backend integration.
- **SQLAlchemy** – Database interaction.
- **SQLite** – Database used by the prototype.

**Frontend**
- **React** – Web interface used by the overall application.

## Repository Scope

This repository is intended to document and showcase my contribution to the Python scheduling and optimization component.

It does not represent the complete original application. The original frontend, database structure, proprietary business data and unrelated application components are outside its scope.

The scheduling module was originally integrated into a larger codebase and relies on project-specific data structures and database components. Therefore, the source files should not be considered a standalone application without the corresponding dependencies or an adapted data-loading layer.

Only code and materials suitable for public release should be included. Sensitive information, proprietary business data and third-party material are excluded from this repository.

## Project Outcome

The project resulted in a working scheduling prototype for the department covered by the initial project scope.

The optimization engine generated employee–workstation–shift–day assignments while considering mandatory constraints and optimization preferences.

The wider platform also supported schedule review, manual adjustments and Excel export in a format compatible with the existing operational workflow.

The prototype was developed and operated in a local development environment; it was not a production deployment. It demonstrated the feasibility of automating a complex workforce scheduling process and provided a foundation for possible future extensions to other departments.

## Academic Context

**Organization and Business Management Challenge 2026**  
University of Trento – Academic Year 2025/2026

Team project developed as part of a university-industry collaboration.
