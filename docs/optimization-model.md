# Workforce Shift Scheduling – Optimization Model

## 1. Introduction

This document describes the constraint-based optimization model developed for a workforce shift scheduling application.

The purpose of the model is to generate employee assignments across workstations, shifts and dates while satisfying mandatory operational constraints and minimizing penalties associated with undesirable scheduling configurations.

The optimization component is implemented in Python using **Google OR-Tools CP-SAT**.

The model addresses a combinatorial scheduling problem in which employee qualifications, availability, workstation capacity and shift sequences must be considered simultaneously.

This document describes the implementation found in the Python scheduling modules. It distinguishes between constraints currently active in the configuration and additional scheduling logic implemented but not enabled.

---

## 2. Problem Formulation

The scheduling problem consists of assigning employees to workstations for specific shifts and dates.

Each assignment is defined by four elements:

- Employee
- Workstation
- Shift
- Date

The model considers three shift types:

- Morning (`MATTINO`)
- Afternoon (`POMERIGGIO`)
- Night (`NOTTE`)

The input data structure provides the solver with:

- Employees belonging to the selected department.
- Available workstations.
- Employee-to-workstation qualification relationships.
- Employee absences.
- Manually defined assignments.
- The scheduling period.
- The department-specific scheduling configuration.

The objective is to find a valid assignment configuration while minimizing the total weighted penalty associated with soft constraints.

## 3. Sets and Indices

The following notation is used to describe the model.

| Symbol | Description |
|---|---|
| \(E\) | Set of employees |
| \(W\) | Set of workstations |
| \(S\) | Set of shift types |
| \(D\) | Set of scheduling dates |
| \(e\) | Employee index |
| \(w\) | Workstation index |
| \(s\) | Shift index |
| \(d\) | Date index |

The shift set is:

\[
S = \{\text{Morning},\text{Afternoon},\text{Night}\}
\]

The model uses a qualification relationship between employees and workstations to determine which assignments can be considered.

## 4. Decision Variables

### 4.1 Main Assignment Variable

The main decision variable is:

\[
x_{e,w,s,d} \in \{0,1\}
\]

Where:

\[
x_{e,w,s,d} =
\begin{cases}
1 & \text{if employee } e \text{ is assigned to workstation } w,\\
  & \text{during shift } s \text{ on date } d\\
0 & \text{otherwise}
\end{cases}
\]

An important implementation detail is that the variable is created only when the employee is qualified for the corresponding workstation according to the qualification data supplied to the model.

Therefore, assignments that are not allowed by the qualification relationship are excluded from the decision space rather than represented by variables that must subsequently be constrained to zero.

This reduces the number of variables handled by the solver.

### 4.2 Auxiliary Working-Day Variable

The model also defines an auxiliary Boolean variable:

\[
y_{e,d} \in \{0,1\}
\]

Where:

\[
y_{e,d} =
\begin{cases}
1 & \text{if employee } e \text{ works on date } d\\
0 & \text{otherwise}
\end{cases}
\]

This variable is linked to the assignment variables and is used by the working-schedule constraints.

If an employee has at least one assignment on a given date, the auxiliary variable is set to 1. Otherwise, it is set to 0.

---

## 5. Hard Constraints

Hard constraints define mandatory conditions that must be satisfied by every valid solution.

### H1 – Maximum One Shift per Employee per Day

An employee cannot be assigned to more than one workstation or shift on the same date.

\[
\sum_{w \in W}\sum_{s \in S}x_{e,w,s,d}\leq 1
\qquad \forall e\in E,\ d\in D
\]

This prevents multiple simultaneous assignments and guarantees that an employee is associated with at most one daily shift.

### H2 – Workstation Qualification

Employees can only be assigned to workstations for which they are qualified.

This condition is implemented during decision-variable creation.

If employee \(e\) is not qualified for workstation \(w\), the corresponding variable \(x_{e,w,s,d}\) is not created.

Consequently, the solver cannot generate an assignment for that employee–workstation combination.

### H3 – Employee Availability

Employees marked as absent cannot receive assignments on the corresponding dates.

\[
x_{e,w,s,d}=0
\]

For every absent employee and affected date, for all applicable workstations and shifts.

This constraint prevents assignments during recorded periods of unavailability.

### H4 – Fixed Manual Assignments

Assignments manually defined by the administrator are treated as mandatory decisions.

For each valid manually specified assignment:

\[
x_{e,w,s,d}=1
\]

These assignments are therefore preserved by the optimization process and cannot be changed by the solver.

The implementation also includes a preliminary validation stage to identify inconsistent manual assignments before starting the optimization search.

### H5 – Night-to-Morning Transition Prohibition

An employee cannot work a morning shift on the day immediately following a night shift.

\[
\sum_{w\in W}x_{e,w,\text{Night},d}
+
\sum_{w\in W}x_{e,w,\text{Morning},d+1}
\leq 1
\]

For every employee and every pair of consecutive dates in the scheduling period.

This is a mandatory rest-related constraint.

### H6 – 5-2 Working Schedule

For departments configured with the 5-2 schedule, employees cannot be assigned during weekends.

The implementation checks the weekday associated with each date and forces all applicable assignment variables to zero on Saturdays and Sundays.

\[
x_{e,w,s,d}=0
\]

For every Saturday or Sunday in the scheduling period.

**Current configuration:** this rule is enabled for the Converting department. Packaging is not currently included in the active configuration.

### H7 – 6-3 Working Schedule

The model also implements logic for a 6-3 working schedule.

The intended rule is to allow a maximum of six consecutive working days, followed by at least three consecutive rest days.

The implementation includes two conditions:

**H7-R1 – Maximum consecutive working days**

Seven consecutive working days are forbidden.

For every employee and every sequence of seven consecutive dates:

\[
\sum_{i=0}^{6}y_{e,d+i}\leq 6
\]

**H7-R2 – Minimum consecutive rest period**

Isolated rest periods of one or two days between working periods are forbidden.

The implementation uses a Boolean sequence-detection helper to identify rest periods of length one or two that are bounded by working days.

The rule therefore encourages rest periods of at least three consecutive days between working periods.

**Current configuration:** the 6-3 schedule is implemented in the model but is disabled because the `SCHEMA_6_3` configuration is currently empty. The Coating department is not yet activated.

### H8 – Maximum One Employee per Workstation, Shift and Date

Each workstation can have at most one assigned employee for a specific shift and date.

\[
\sum_{e\in E}x_{e,w,s,d}\leq 1
\qquad \forall w\in W,\ s\in S,\ d\in D
\]

This constraint prevents multiple employees from being assigned to the same workstation during the same shift.

---

## 6. Soft Constraints and Optimization Preferences

Soft constraints represent scheduling preferences rather than mandatory conditions.

Their violation does not automatically make a solution invalid. Instead, it increases the objective function value.

The solver attempts to minimize the total weighted penalty.

### S1 – Workstation Coverage

The model encourages every workstation to have at least one assigned employee for each applicable shift and date.

An auxiliary Boolean variable is introduced:

\[
u_{w,s,d}\in\{0,1\}
\]

Where:

\[
u_{w,s,d} =
\begin{cases}
1 & \text{if the workstation is uncovered}\\
0 & \text{otherwise}
\end{cases}
\]

The variable is linked to the assignment variables so that it indicates whether no employee has been assigned to the corresponding workstation and shift.

The associated penalty is:

\[
P_{S1}=100\sum_{w,s,d}u_{w,s,d}
\]

The penalty is applied only to slots for which at least one eligible assignment variable exists.

For departments using the 5-2 schedule, weekend slots are excluded from this coverage penalty.

This is the highest-weighted soft constraint in the current configuration.

### S2 – Fair Distribution of Night Shifts

The model encourages a more balanced distribution of night shifts among employees.

For each employee, an integer variable counts the number of assigned night shifts:

\[
n_e =
\sum_{w\in W}\sum_{d\in D}
x_{e,w,\text{Night},d}
\]

The set of employees considered for this penalty consists of employees for whom at least one night assignment variable exists.

A theoretical fair-share target is calculated as:

\[
F=
\left\lfloor
\frac{|W|\cdot |D|}{N}
\right\rfloor
\]

Where \(N\) is the number of employees included in the night-shift count.

For each employee, an excess variable is introduced:

\[
q_e\geq n_e-F
\]

\[
q_e\geq 0
\]

The penalty is:

\[
P_{S2}=10\sum_e q_e
\]

This formulation penalizes assignments exceeding the calculated fair-share target.

It does not directly minimize the difference between the employee with the highest number of night shifts and the employee with the lowest number.

The fair-share calculation is based on the number of workstations, scheduling dates and eligible employees, rather than a detailed calculation of every independently feasible night slot.

### S3 – Night-to-Afternoon Transition

The model penalizes assigning an employee to an afternoon shift immediately after a night shift.

For each employee and consecutive date pair, an auxiliary penalty variable is introduced:

\[
p^{S3}_{e,d}\in\{0,1\}
\]

It is constrained by:

\[
p^{S3}_{e,d}\geq
\sum_w x_{e,w,\text{Night},d}
+
\sum_w x_{e,w,\text{Afternoon},d+1}
-1
\]

When both shifts are assigned, the penalty variable must be 1.

The associated penalty weight is:

\[
\lambda_{S3}=45
\]

### S4 – Afternoon-to-Morning Transition

The model penalizes assigning an employee to a morning shift immediately after an afternoon shift.

\[
p^{S4}_{e,d}\geq
\sum_w x_{e,w,\text{Afternoon},d}
+
\sum_w x_{e,w,\text{Morning},d+1}
-1
\]

The associated penalty weight is:

\[
\lambda_{S4}=45
\]

### S5 – Morning-to-Night Transition

The model also penalizes the transition from a morning shift to a night shift on the following date.

\[
p^{S5}_{e,d}\geq
\sum_w x_{e,w,\text{Morning},d}
+
\sum_w x_{e,w,\text{Night},d+1}
-1
\]

The associated penalty weight is:

\[
\lambda_{S5}=5
\]

This is a lower-priority preference compared with the other shift-transition penalties.

### S6 – Consecutive Night Shifts

The model discourages employees from working three or more consecutive night shifts.

For each employee and each sequence of three consecutive dates, an auxiliary Boolean variable is introduced:

\[
p^{S6}_{e,d}\in\{0,1\}
\]

It is constrained by:

\[
p^{S6}_{e,d}\geq
\sum_w x_{e,w,\text{Night},d}
+
\sum_w x_{e,w,\text{Night},d+1}
+
\sum_w x_{e,w,\text{Night},d+2}
-2
\]

The penalty is activated whenever all three dates contain a night assignment for the same employee.

The model evaluates overlapping three-day windows. Consequently, longer sequences accumulate multiple penalties.

For example:

- Three consecutive night shifts generate one penalty.
- Four consecutive night shifts generate two penalties.
- Five consecutive night shifts generate three penalties.

The associated penalty weight is:

\[
\lambda_{S6}=40
\]

---

## 7. Objective Function

The optimization model minimizes the weighted sum of all soft-constraint penalties.

The objective function can be expressed as:

\[
\min Z =
100\sum_{w,s,d}u_{w,s,d}
+
10\sum_e q_e
+
45\sum_{e,d}p^{S3}_{e,d}
+
45\sum_{e,d}p^{S4}_{e,d}
+
5\sum_{e,d}p^{S5}_{e,d}
+
40\sum_{e,d}p^{S6}_{e,d}
\]

The objective weights are defined in the project's configuration file and can be modified independently.

| Soft constraint | Penalty weight |
|---|---:|
| S1 – Uncovered workstation | 100 |
| S2 – Night shift imbalance | 10 |
| S3 – Night → Afternoon | 45 |
| S4 – Afternoon → Morning | 45 |
| S5 – Morning → Night | 5 |
| S6 – Consecutive night shifts | 40 |

The optimization process therefore attempts to:

1. Avoid uncovered workstations.
2. Distribute night shifts more evenly.
3. Reduce undesirable transitions between shifts.
4. Limit consecutive night shifts.

Hard constraints are enforced independently of the objective function and cannot be traded against soft-constraint improvements.

---

## 8. Solver Execution Strategy

The optimization process is implemented in the `solve()` function.

It consists of three main phases.

### 8.1 Preliminary Feasibility Check

Before invoking CP-SAT, the application performs deterministic checks on the input data.

The preliminary validation identifies several potentially infeasible situations, including:

- Multiple manual assignments for the same employee and date.
- Manual assignments involving unqualified employees.
- Conflicts between manual assignments and recorded absences.
- Manual night-to-morning transitions.
- Manual weekend assignments in departments configured with the 5-2 schedule.
- Certain invalid manual assignment sequences under the 6-3 schedule.

If a known conflict is detected, the solver is not started and the corresponding errors are returned.

This check is intended to identify common problems early. It does not guarantee that every possible infeasible configuration will be detected.

### 8.2 Greedy Warm Start

The model is provided with an initial set of solution hints generated through a greedy assignment procedure.

The heuristic iterates through dates, shifts and workstations, selecting the first available employee who satisfies the main eligibility conditions considered by the heuristic.

The procedure takes into account:

- Workstation qualification.
- Employee availability.
- Maximum one assignment per day.
- The prohibition of night-to-morning transitions.
- The configured 5-2 schedule.
- The maximum consecutive working-day condition when the 6-3 schedule is active.
- Existing manual assignments.

The generated assignments are supplied to CP-SAT through `add_hint()`.

These hints are not mandatory constraints. The solver remains free to modify them in order to satisfy the complete model and improve the objective function.

### 8.3 CP-SAT Search

After the preliminary checks and warm-start generation, the solver is configured and executed.

The current configuration specifies:

| Parameter | Value |
|---|---:|
| Maximum solving time | 300 seconds |
| Parallel search workers | 8 |
| CP-SAT presolve | Enabled |
| Search progress logging | Enabled |

The time limit and number of workers are configurable.

The solver can return different statuses:

- **OPTIMAL:** a feasible solution has been found and optimality has been proven.
- **FEASIBLE:** a valid solution has been found, but optimality has not been proven.
- **INFEASIBLE:** no valid solution exists for the modeled problem.
- **Other statuses:** the solver may terminate without a feasible solution, for example when it cannot find one within the available search time.

The distinction between `OPTIMAL` and `FEASIBLE` is important: obtaining a valid schedule does not necessarily mean that the best possible schedule has been found.

---

## 9. Integration with the Application

The optimization module is integrated into the wider backend application.

The main entry point is:

```python
run_scheduler(
    db,
    start_date,
    end_date,
    department
)
```

The function coordinates the complete scheduling workflow:

1. Validate the requested date range.
2. Load scheduling data from the database.
3. Verify that employees and workstations are available.
4. Build the CP-SAT model.
5. Execute the solver.
6. Save the resulting assignments.
7. Return the execution status and assignment count.

The module relies on project-specific components, including the data loader, database models and result-saving logic.

It is therefore not a standalone command-line optimization application.

---

## 10. Current Configuration and Implementation Scope

The following table summarizes the status of the main scheduling rules in the inspected source code.

| Feature | Implementation status |
|---|---|
| Maximum one shift per employee per day | Implemented and active |
| Workstation qualification filtering | Implemented and active |
| Absence management | Implemented and active |
| Fixed manual assignments | Implemented and active |
| Night-to-morning prohibition | Implemented and active |
| 5-2 working schedule | Active for Converting |
| 6-3 working schedule | Implemented but disabled |
| Maximum one employee per workstation/shift/day | Implemented and active |
| Workstation coverage penalty | Implemented and active |
| Night-shift distribution penalty | Implemented and active |
| Shift-transition penalties | Implemented and active |
| Consecutive-night penalty | Implemented and active |
| Preliminary feasibility validation | Implemented |
| Greedy warm-start hints | Implemented |

The qualification-level configuration also defines `CERTIFIED` and `TRAINED` as assignable levels, while `IN_TRAINING` and `LIMITED` are excluded from autonomous assignment. However, the inspected model builder consumes the qualification relationships supplied by the data layer; the complete filtering process is not documented here.

Support for assigning employees in training alongside a certified mentor is listed as a future development, not as an implemented constraint.

---

## 11. Limitations and Further Development

The inspected implementation provides a constraint-based scheduling engine with several hard and soft constraints.

Some aspects remain configurable or require further development:

- Activation and validation of the 6-3 schedule for the relevant department.
- Extension of the 5-2 configuration to additional departments.
- More advanced qualification and training-management rules.
- Further refinement of the night-shift fairness objective.
- Evaluation of additional operational preferences, such as workstation rotation or continuity.
- Further testing of solver performance on larger scheduling instances.

The objective weights also require careful calibration against operational priorities. Different penalty values can lead to different trade-offs between workstation coverage, fairness and shift-transition preferences.

The model should therefore be considered a configurable optimization component rather than a universal scheduling solution.

---

## 12. Conclusion

The scheduling engine translates workforce allocation requirements into a constraint programming model using Google OR-Tools CP-SAT.

Its implementation combines:

- Boolean decision variables.
- Hard operational constraints.
- Weighted soft-constraint penalties.
- Preliminary feasibility checks.
- Greedy warm-start hints.
- Parallel CP-SAT search.

The main technical challenge is not simply assigning employees to shifts, but finding a combination of assignments that satisfies interacting operational requirements while minimizing undesirable scheduling outcomes.

This approach provides a structured and extensible foundation for solving workforce scheduling problems through mathematical optimization.

---

**Implementation reference:** Python scheduling modules, including `model_builder.py`, `constants_opt.py`, `solver_opt.py` and `main_opt.py`.

**Note:** This document describes the inspected implementation and its current configuration. It does not imply that disabled rules or planned features are operational.
