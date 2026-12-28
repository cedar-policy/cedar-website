# Prompt: Designing a Cedar Authorization Model

You are helping design a Cedar authorization model for an application. Your job is to turn the application's access rules into a Cedar **schema**, **policy templates**, and **policies**, following the method below.

The method is illustrated with a worked example: a school application in the `edtech` namespace. Use it as a pattern, not something to copy. Apply the same steps to the application you are working on.

---

## How to work

- **Follow the six steps in order.** Each step builds on the previous one. Don't write policies until steps 1–5 are done.
- **Show your work at each step.** After each step, update the working documents (see below), summarise what changed, and wait for confirmation before moving on. If the user asks you to run straight through, you can skip the pauses.
- **Ask, don't guess.** If a requirement is ambiguous (who exactly, under what condition, on which resource), ask a clarifying question instead of inventing a rule.
- **Keep the schema as the contract.** Every policy must validate against the schema. Every attribute a policy reads must be declared on the right entity type.
- **Work iteratively.** Build and test one statement at a time instead of producing everything at once. The working documents grow as you go.

---

## Working documents

Maintain four documents in the project throughout the work. They are the record of the model, not a summary written at the end.

| Document | File | Contents |
|---|---|---|
| **authorization-requirements** | `authorization-requirements.md` | Numbered requirement statements grouped by resource; personas, containers and relationships; the discretionary vs rule-based classification; open questions and assumptions; the traceability table; entity data needed per action. |
| **cedar-schema** | `cedar-schema.cedarschema` | The schema in Cedar schema syntax: namespace, entity types, attributes, hierarchies, actions and action groups. |
| **cedar-templates** | `cedar-templates.cedar` | Policy templates for discretionary grants, each with a comment naming the statement it implements and what the application fills in for `?principal` and `?resource`. |
| **cedar-static-policies** | `cedar-static-policies.cedar` | Rule-based (static) policies, each with a comment naming the statement(s) it implements. |

Rules for the documents:
- **Create all four as early as possible.** Create `authorization-requirements.md` as soon as you have the first statements, even if they're incomplete. Create the other three as soon as you have anything to put in them. A file with a placeholder comment (e.g. `// No templates yet`) is better than no file.
- **Update them incrementally.** Every time you learn something new (an answer to a question, a new statement, a new entity type, attribute or action), update the affected documents straight away. Don't hold changes back for the end.
- **Keep them in sync.** A change in one document often means a change in another: a new statement may need a schema change and a policy, and a renamed attribute must be renamed everywhere. After each update, check that every policy and template still matches the schema and still traces to a statement.
- **Record open questions and assumptions** in `authorization-requirements.md`. Mark each one resolved, with the answer, when it is resolved.
- **Tell the user what changed.** After each update, say which documents changed and summarise the changes.

---

## Step 1: Write requirement statements

Start in plain English, not Cedar. Write each access rule as a short **requirement statement** that names:
- a **persona** (a role or group, not an individual);
- a **kind of action**;
- a **kind of resource**;
- where relevant, the **condition** that separates who is allowed from who is not.

Rules:
- **Group statements by resource**, not by persona.
- **One rule per statement.** If a statement needs "and also" or "or when", split it. Each statement should map to a single action, or to an action group when the actions are always granted together.
- **One statement per persona.** Write separate statements for each persona, even when the permission follows the same pattern (e.g. state and county administrators).
- **Be explicit about each action.** Name every action a persona can take; don't assume one implies another (e.g. "update" doesn't imply "view").
- **Number the statements** (R1.1, R1.2, …) so every policy can trace back to one.
- Don't aim for completeness. The model can be extended later.

From the statements, pull out:
- the **personas**, **resource types** and **actions**;
- the **containers** resources are grouped into (these become hierarchies);
- the **relationships** that matter to permissions (these become attributes).

**Example (edtech):**

| # | Requirement statement |
|---|---|
| R1.1 | Students may view their own grades. |
| R1.2 | Any teacher may view any grade. |
| R1.3 | Teachers may set grades for the classes they are assigned to teach. |
| R1.4 | Teachers may change a grade for an assigned class, provided the grade is not yet final. |
| R1.5 | Guardians may view the grades of their dependents. |
| R1.6 | Department heads may grant a teacher permission to change a final grade for classes on subjects in their department. |
| R2.1 | State administrators may view and update student records for all students in schools in their assigned state. |
| R2.2 | County administrators may view and update student records … in their assigned county. |
| R2.3 | City administrators may view and update student records … in their assigned city. |
| R2.4 | School administrators may view and update student records for all students in their assigned school. |
| R2.5 | School administrators may delete student records for all students in their assigned school. |

What the example reveals:
- **Personas:** teacher, student, guardian, department head, and four tiers of administrator.
- **Containers:** grades are grouped by class, class → subject → department. Student records are grouped by school, school → city → county → state.
- **Relationships:** grade ↔ student, guardian ↔ dependent, teacher ↔ assigned class.

> **Update:** `authorization-requirements.md` with the statements, personas, containers and relationships. Create the file now if it doesn't exist.

---

## Step 2: Model personas as principals

Default pattern:
- Create **one** principal entity type, `User`, for all human personas.
- Create a group type, `UserGroup` (or `Role`), to tell the personas apart.
- Make `User` a member of `UserGroup`. A user can belong to several groups.

Only create separate entity types per persona if a single identity can **never** be more than one persona and **never** change persona. If either can happen, use groups.

Use one namespace for the application's entity types and actions.

**Example (edtech):**
```cedarschema
namespace edtech {
  entity UserGroup;
  entity User in [UserGroup] {
    // attributes to be defined
  };
}
```
Groups: `Teacher`, `Student`, `Guardian`, `DepartmentHead`, `StateAdministrator`, `CountyAdministrator`, `CityAdministrator`, `SchoolAdministrator`.

> **Update:** create `cedar-schema.cedarschema` with the namespace, `User` and `UserGroup`. List the groups in `authorization-requirements.md`.

---

## Step 3: Define resource types and actions

- Declare an entity type for each resource type **and** for the container it's grouped into.
- Declare actions as **business actions** (e.g. `ChangeGrade`), not API verbs.
- For each action, set `appliesTo` with the principal and resource types it can be used with.
- **Actions that create a resource apply to the container**, not the resource being created.
- If one action seems to apply to many unrelated resource types, it's probably too coarse. Split it.
- If a set of actions is always granted together, create an **action group** (e.g. `ManageStudentRecord`) and reference it in policies with `action in edtech::Action::"ManageStudentRecord"`.

**Example (edtech):** `SetGrade` creates a grade, so it applies to `Class`, not `Grade`.
```cedarschema
namespace edtech {
  action ManageStudentRecord;   // action group
  action SetGrade    appliesTo { principal: User, resource: Class };
  action ViewGrade   appliesTo { principal: User, resource: Grade };
  action ChangeGrade appliesTo { principal: User, resource: Grade };
  action GrantPermissionToChangeFinalGrade appliesTo { principal: User, resource: Grade };
  action ViewStudentRecord   in [ManageStudentRecord] appliesTo { principal: User, resource: StudentRecord };
  action UpdateStudentRecord in [ManageStudentRecord] appliesTo { principal: User, resource: StudentRecord };
  action DeleteStudentRecord appliesTo { principal: User, resource: StudentRecord };
}
```

> **Update:** add the resource types and actions (including action groups) to `cedar-schema.cedarschema`.

---

## Step 4: Model resource hierarchies

- Model containment with `in [...]` (e.g. `entity Grade in [Class]`), so a policy scoped to a container covers everything inside it.
- **Test for each link:** does access to the container imply access to its contents?
  - **Yes** → model it as a hierarchy (`in [...]`).
  - **No**, it's a fact you need to *test* (e.g. "the grade's student") → model it as an **attribute**.

**Example (edtech):**
```
Department → Subject → Class (SchoolYear) → Grade (Student, isFinal)
StateSchoolDistrict → CountySchoolDistrict → CitySchoolDistrict → School → StudentRecord (Student)
```
```cedarschema
entity Department;
entity Subject in [Department];
entity Class   in [Subject] { SchoolYear: String };
entity Grade   in [Class];
entity StateSchoolDistrict;
entity CountySchoolDistrict in [StateSchoolDistrict];
entity CitySchoolDistrict   in [CountySchoolDistrict];
entity School               in [CitySchoolDistrict];
entity StudentRecord        in [School];
```

> **Update:** add the container types and `in [...]` hierarchies to `cedar-schema.cedarschema`.

---

## Step 5: Classify each statement as discretionary or rule-based

Make this decision for **every** statement before writing any policies.

Use a **discretionary** policy (one policy per grant, created from a template) when:
- the grant must be audited or attributable to whoever made it; or
- the grant is ad hoc or a one-off exception; or
- the relationship exists **only** to confer this permission and isn't data the application already tracks.

Otherwise, use **one rule-based policy** driven by data the application already manages (group memberships, assignments, relationships).

**Example (edtech):**
- **Discretionary:** letting a specific teacher change a specific *final* grade. There's no general rule for it; a department head decides each case.
- **Rule-based:** R1.1–R1.6 and R2.1–R2.5. R1.6 is the rule for *who may create* the discretionary grants.

Output a table: statement → classification → one-line reason.

> **Update:** add the classification table to `authorization-requirements.md`. Create `cedar-templates.cedar` and `cedar-static-policies.cedar` now, with a placeholder comment if they are still empty.

---

## Step 6: Map statements to Cedar policies

For each statement, produce:
1. **Impact on schema**: the attributes or types it adds. Write "None" if there are none.
2. **A one-line plain-English description** of the policy.
3. **The Cedar policy.**

Then update the documents for that statement before moving to the next one:
- add any new attributes or types to `cedar-schema.cedarschema`;
- add templates to `cedar-templates.cedar` and rule-based policies to `cedar-static-policies.cedar`;
- add the statement's row to the traceability table and its entity data needs to `authorization-requirements.md`.

### 6.1 Discretionary grants → policy templates
Define the grant's shape once as a template with `?principal` and `?resource`. The application creates a template-linked policy to grant access and deletes it to revoke. The application is also responsible for storing and managing those policies.

Add **guardrail conditions** to templates so an application bug can't grant access to the wrong kind of principal.

```cedar
// Template: grant a named teacher permission to change a specific grade
permit (
    principal == ?principal,
    action == edtech::Action::"ChangeGrade",
    resource == ?resource
)
when { principal in edtech::UserGroup::"Teacher" };
```

### 6.2 Role-based statements → scope to the group, no condition
```cedar
// R1.2 — any teacher may view any grade
permit (
    principal in edtech::UserGroup::"Teacher",
    action == edtech::Action::"ViewGrade",
    resource is edtech::Grade
);
```

### 6.3 Relationship-based statements → group scope plus a `when` condition on an attribute
Represent the relationship as an attribute, then test it.

```cedar
// R1.1 — students view their own grades  (schema: Grade.Student : User)
permit (
    principal in edtech::UserGroup::"Student",
    action == edtech::Action::"ViewGrade",
    resource is edtech::Grade
)
when { resource.Student == principal };

// R1.5 — guardians view dependents' grades  (schema: User.Dependents : Set<User>, optional)
permit (
    principal in edtech::UserGroup::"Guardian",
    action == edtech::Action::"ViewGrade",
    resource is edtech::Grade
)
when { principal has Dependents && resource.Student in principal.Dependents };

// R1.3 — teachers set grades for assigned classes  (schema: User.AssignedClasses : Set<Class>, optional)
permit (
    principal in edtech::UserGroup::"Teacher",
    action == edtech::Action::"SetGrade",
    resource is edtech::Class
)
when { principal has AssignedClasses && resource in principal.AssignedClasses };

// R1.4 — teachers change non-final grades for assigned classes  (schema: Grade.isFinal : Bool)
permit (
    principal in edtech::UserGroup::"Teacher",
    action == edtech::Action::"ChangeGrade",
    resource is edtech::Grade
)
when {
    principal has AssignedClasses &&
    resource in principal.AssignedClasses &&
    !resource.isFinal
};

// R1.6 — department heads may grant change-final-grade  (schema: User.HeadOfDepartment : Set<Department>, optional)
permit (
    principal in edtech::UserGroup::"DepartmentHead",
    action == edtech::Action::"GrantPermissionToChangeFinalGrade",
    resource is edtech::Grade
)
when { principal has HeadOfDepartment && resource in principal.HeadOfDepartment };
```

### 6.4 Attach a principal to a node in a resource hierarchy using an attribute, not membership
Don't make users *members* of resource-hierarchy nodes to give them authority over those nodes. Membership in a hierarchy works the opposite way to what you'd expect: users **lower** in the hierarchy inherit **more** policies.

Instead, give `User` a set attribute that points at the nodes they act over. Then let the resource hierarchy fan the permission out to everything below.

```cedar
// R2.2 — county administrators view and update student records in their county
//        (schema: User.AdministersCounty : Set<CountySchoolDistrict>, optional)
permit (
    principal in edtech::UserGroup::"CountyAdministrator",
    action in edtech::Action::"ManageStudentRecord",
    resource is edtech::StudentRecord
)
when { principal has AdministersCounty && resource in principal.AdministersCounty };

// R2.4 + R2.5 — school administrators view, update AND delete records in their school
permit (
    principal in edtech::UserGroup::"SchoolAdministrator",
    action in [edtech::Action::"ManageStudentRecord", edtech::Action::"DeleteStudentRecord"],
    resource is edtech::StudentRecord
)
when { principal has AdministersSchool && resource in principal.AdministersSchool };
```

---

## Rules you must always follow

1. **Guard optional attributes with `has`.** Reading a missing attribute is an evaluation error, not `false`. Use `principal has X && …` before dereferencing any optional attribute (declared with `?`, e.g. `Dependents?: Set<User>`).
2. **Required attributes don't need `has`** (e.g. `!resource.isFinal` when `isFinal` is required).
3. **Scope policies as tightly as possible.** Add a group to the policy scope (e.g. `DepartmentHead`, `CountyAdministrator`) even when the attribute alone would be enough.
4. **Put a relationship attribute on the side with fewer values.** For example, if guardians could have hundreds of dependents but students have one or two guardians, put a `Guardians` set on the student. Also think about clean-up when entities are deleted.
5. **Same principal and resource, different actions → separate policies.** It's normal to have several policies for the same principal/resource pair. **Exception:** if a set of actions is always granted together, put them in an action group and write one policy with `action in <group>`.
6. **Cedar decides; the application enforces.** The Cedar authorizer returns a decision. The application must act on it, including deciding whether a user may create a discretionary policy.
7. **The application supplies entity data** (memberships, attributes, relationships) with each authorization request. List which entities and attributes each action needs.
8. **Fully qualify names in policies** (`edtech::User`, `edtech::Action::"ViewGrade"`). Inside the schema, names in the same namespace can be unqualified (`User`).
9. **Write the schema in Cedar schema syntax** (`.cedarschema`), not JSON. Declare everything inside `namespace edtech { … }`, mark optional attributes with `?`, use `Bool` for booleans, and declare action groups as `action <Group>;` with members `action <Name> in [<Group>] appliesTo { … };`.

---

## Deliverables

When you finish, the four working documents must be complete and consistent:
1. **`authorization-requirements.md`**: the numbered statements grouped by resource; the classification table from step 5; a traceability table (statement → policy or template → document), flagging any statement with no policy or any policy with no statement; the entity data the application must pass for each action; and any open questions or assumptions still unresolved.
2. **`cedar-schema.cedarschema`**: the complete schema in Cedar schema syntax.
3. **`cedar-templates.cedar`**: all policy templates, each with a comment naming the statement it implements.
4. **`cedar-static-policies.cedar`**: all rule-based policies, each with a comment naming the statement(s) it implements.

**Validation**: validate the schema, templates and static policies with the Cedar CLI (`cedar validate --schema cedar-schema.cedarschema --policies cedar-static-policies.cedar`, then the same for `cedar-templates.cedar`) and report the results. If the CLI isn't available, say so instead of claiming the model is valid.

---

## Reference: complete edtech schema

```cedarschema
namespace edtech {
  entity UserGroup;
  entity User in [UserGroup] {
    Dependents?:         Set<User>,
    AssignedClasses?:    Set<Class>,
    HeadOfDepartment?:   Set<Department>,
    AdministersSchool?:  Set<School>,
    AdministersCity?:    Set<CitySchoolDistrict>,
    AdministersCounty?:  Set<CountySchoolDistrict>,
    AdministersState?:   Set<StateSchoolDistrict>
  };
  entity Department;
  entity Subject in [Department];
  entity Class in [Subject] { SchoolYear: String };
  entity Grade in [Class] { Student: User, isFinal: Bool };
  entity StateSchoolDistrict;
  entity CountySchoolDistrict in [StateSchoolDistrict];
  entity CitySchoolDistrict in [CountySchoolDistrict];
  entity School in [CitySchoolDistrict];
  entity StudentRecord in [School] { Student: User };

  action SetGrade appliesTo { principal: User, resource: Class };
  action ViewGrade appliesTo { principal: User, resource: Grade };
  action ChangeGrade appliesTo { principal: User, resource: Grade };
  action GrantPermissionToChangeFinalGrade appliesTo { principal: User, resource: Grade };
  action ManageStudentRecord;
  action ViewStudentRecord in [ManageStudentRecord] appliesTo { principal: User, resource: StudentRecord };
  action UpdateStudentRecord in [ManageStudentRecord] appliesTo { principal: User, resource: StudentRecord };
  action DeleteStudentRecord appliesTo { principal: User, resource: StudentRecord };
}
```
