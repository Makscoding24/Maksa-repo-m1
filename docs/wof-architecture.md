# 1. Introduction and Goals

## 1.1. Stakeholder

Any person, group, or organization with an interest or concern in our project.

```markdown
| Who                                  | Intention / Needs                                                                              |
| ------------------------------------ | ---------------------------------------------------------------------------------------------- |
| SW Enthusiasts & Aspiring Architects | Learn RE & SW Arc Doc. Learn Fullstack Web Development from conception to deployment.          |
| Instructor                           | Reach 10 Millions of students and give them the highest quality software development training. |
| Online Education Platform            | Attract Millions of Students.                                                                  |
```

## 1.2. Introduction

The main goal of the software system to build is to provide a clear insight into the entire development process of a full-stack web application. That is:

- Requirements Gathering
- Software Architecture Documentation
- Development Environment setup
- Web-App Development with Frontend, Backend and Database
- Local Deployment to Ubuntu VM accessible over the internet
- Virtual Private Server Deployment accessible over the internet
- Dedicated domain name usage and secure access over the internet

For this purpose will we use a simple web app as a practical example: the game 'Wheel Of Fortune' which we will develop from conception to deployment.

## 1.3. Top functional requirements

[FRs](./wof-requirements.md)

## 1.4. Top Quality Goals

```markdown
| No.  | Quality Goal | Description                                                                                              |
| ---- | ------------ | -------------------------------------------------------------------------------------------------------- |
| QG1. | Maintainable | Modular & readable code structure with clear separation of FE, BE & DB and easy to understand doc.       |
| QG2. | Portable     | Execution across multiple platforms (Windows, macOS, Linux, mobile OS) & deployment to local & VPS envs. |
| QG3. | Easy to use  | User-friendly interface with proper feedback mechanisms and accessibility via the internet.              |
```

# 2 Architecture Constraints

```markdown
| No.  | Quality Goal   | Description / Motivation                                    |
| ---- | -------------- | ----------------------------------------------------------- |
| AC1. | Ubuntu VM      | Consistency among all participants & cloud env preparation. |
| AC3. | Dev Tools      | VS Code, Git, GitHub, XAMPP.                                |
| AC3. | Dev Frameworks | ARC42, C4-Model, MarkDown, PlantUml, Draw.io.               |
| AC2. | FE TECH        | HTML / CSS / Javascript because of simplicity.              |
| AC3. | BE TECH        | Node.js / Express because of simplicity.                    |
| AC3. | DB TECH        | FS & MariaDB because of simplicity.                         |
| AC3. | Language       | Englisch due to reach                                       |
```

# 3. Context and Scope {#section-context-and-scope}

[Context Diagram](./diagrams/3.wof-context.puml)

# 4 Solution Strategy

# 5 Building Block View {#section-context-and-scope}

[Software Components](./diagrams/5.wof-sw_components.puml)

[Backend white box view](./diagrams/5.wof-backend_white_box.drawio)

## Interface: Frontend ↔ Backend (REST API)

FE communicates with BE via a JSON-based REST API over HTTP.

- **Base API URL:** `http://localhost:3000/api`
- **Protocol:** HTTP
- **Data format:** JSON
- **Data Transfer Objects(DTO):**

```javascript
interface GameState {
  wins: number;
  losses: number;
  lastResult: string;
}
```

- **Endpoints**

```markdown
| Endpoint | Method | Description              | Req Body | Resp (JSON) Example                                 |
| -------- | ------ | ------------------------ | -------- | --------------------------------------------------- |
| `/`      | GET    | Fetch current game state | –        | `{ "wins": 2, "losses": 1, "lastResult": "1000€" }` |
| `/spin`  | POST   | Spin wheel, update stats | –        | `{ "wins": 3, "losses": 1, "lastResult": "Blank" }` |
| `/reset` | POST   | Reset statistics to zero | –        | `{ "wins": 0, "losses": 0, "lastResult": null }`    |
```

- **Error handling:** Error responses are returned with HTTP status 500 and a JSON error message.

# 6 Runtime View {#section-runtime-view}

# 7 Deployment View {#section-deployment-view}

## Development Environment

[Develoment Env](./diagrams/7.wof-dev_environment.puml)

## Local Environment Deployment

[Local Deployment - Component View](./diagrams/7.wof-local_env_deployment.puml)

[Local Deployment - Network View](./diagrams/7.wof-local_env_network-view.drawio)

## Integration Environment Deployment

[Int Deployment - Component View](./diagrams/7.wof-int_env_deployment.puml)

[Int Deployment - Network View](./diagrams/7.wof-int_env_network-view.drawio)

# 8 Cross-cutting Concepts {#section-concepts}

## Data Access with Repository Pattern Concept

Rationale: 
- Decouple core app business logic from the data persistence layer 
- Core Benefits: 
  * Ability to easily switch data sources
  * Clean Code (Separation of concerns, better testability, easy Maintainability)

Architectural Consequences: 
- Introduces an abstraction layer and requires dedicated repository modules.

# 9 Architecture Decisions {#section-design-decisions}

Fronten Technology

- Problem Statement
  Which FE Tech to use for our purposes...?

- Decision Drivers
  -> most important factors

\*Considered Options

- 1.  HTML/CSS Javascript (SInce it )
      Note: considered just one option, because it was prescribed in the constraints

Decisions Outcome: 01

## Communication between Frontend & Backend

- Problem Statement
  Which communication protocol to use between FE & BE...?

- Decision Drivers
  -> most important factors

- Considered Options

* O1. REST API
  Note: considered just one option, because it was prescribed in the constraints

- Decision Outcome: O1

## Backend Technology

- Problem Statement
  Which BE Tech to use for our purposes...?

- Decision Drivers
  -> most important factors

- Considered Options

* O1. Node.Js/Express
  Note: considered just one option, because it was prescribed in the constraints

- Decision Outcome: O1

# 10 Quality Requirements {#section-quality-scenarios}

[NFRs] (./wof/requirements.md)

# 11 Risks and Technical Debts

# 12 Glossary

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 66%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;">Term</th>
<th style="text-align: left;">Definition</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><p><em>&lt;Term-1&gt;</em></p></td>
<td style="text-align: left;"><p><em>&lt;definition-1&gt;</em></p></td>
</tr>
<tr>
<td style="text-align: left;"><p><em>&lt;Term-2&gt;</em></p></td>
<td style="text-align: left;"><p><em>&lt;definition-2&gt;</em></p></td>
</tr>
</tbody>
</table>
