# Lab: Prompt Engineering for Software Engineering Tasks

**Student Name:** [Your Name]

## Exercise A: Explaining the SDLC

### Prompt 1: Zero-Shot

**Prompt**

> Explain the Software Development Life Cycle (SDLC).

**AI Response**

The Software Development Life Cycle (SDLC) is a structured process for planning and building software. It commonly includes requirements analysis, system and software design, implementation, testing, deployment, and maintenance. During requirements analysis, stakeholders identify what the software must do and the conditions it must satisfy. The design phase turns those requirements into a plan for the system's architecture, interfaces, data, and components. Developers then implement the design through coding and configuration. Testing verifies that the software meets requirements and is free from serious defects. Finally, the software is deployed for use and maintained through updates, fixes, security improvements, and possible enhancements. Following an SDLC helps teams manage scope, quality, costs, schedules, risks, and communication.

**3–5 Sentence Summary**

The SDLC is a structured process that guides a software project from initial requirements through retirement or replacement. It usually consists of requirements analysis, design, implementation, testing, deployment, and maintenance. Each phase produces work that supports the following phase and helps the team catch problems early. The process improves organization and reduces the risk of unclear requirements or unexpected defects. In short, the SDLC provides a repeatable framework for creating dependable software.

---

### Prompt 2: Role Prompting

**Prompt**

> Act as a software engineering lecturer. Explain the Software Development Life Cycle (SDLC) to an introductory computer science student in a clear, engaging, table-based format with these columns: Phase, Purpose, and Key Activities.

**AI Response**

| Phase | Purpose | Key Activities |
|---|---|---|
| Planning | Decide whether the project is feasible and worth doing | Define objectives, estimate costs and schedules, identify stakeholders, assess risks, and determine scope |
| Requirements Analysis | Define what users need the system to do | Interview stakeholders, document functional and non-functional requirements, and resolve ambiguous expectations |
| System and Software Design | Convert requirements into a practical technical plan | Choose architecture and technologies, design components and interfaces, and create data and security designs |
| Implementation | Build the software described in the design | Write code, integrate modules, configure environments, and use version control and code reviews |
| Testing | Verify that the system works correctly and is ready for use | Perform unit, integration, system, acceptance, security, and performance testing, then record and correct defects |
| Deployment | Release the verified system to its users | Prepare infrastructure, migrate data if needed, configure the release, deploy the application, and monitor the launch |
| Maintenance | Keep the system useful, secure, and reliable after release | Fix defects, apply security patches, correct issues, improve performance, and add approved features |

**3–5 Sentence Summary**

The SDLC is a sequence of phases that moves a software project from planning to long-term maintenance. Each phase has a clear purpose, and the key activities describe the work performed during that phase. In the planning and requirements phases, the team defines goals and determines what to build. Design and implementation then turn those requirements into a working system. Testing and deployment validate and deliver the result, while maintenance keeps it secure and useful.

---

### Comparison

The role-prompted response was more useful because it specified both the audience and the desired format. It presented the phases in a compact table that is easy for an introductory computer science student to scan and understand. The zero-shot response was accurate and complete, but it was presented only as continuous prose and required more effort to identify and compare each phase.

I changed the second prompt by assigning the AI the role of a software engineering lecturer, naming introductory computer science students as the audience, and requiring a table with defined columns. These changes affected the response by making it more structured, educational, and approachable. The role encouraged clear explanations and suitable terminology, the audience reduced unnecessary technical detail, and the table format improved organization and readability.

## Exercise B: Software Development Models

**Prompt**

> Act as a senior software engineering consultant. Create a concise recommendation table for a company choosing a development model. Consider these situations: (1) a project with stable, clearly defined requirements, (2) a startup whose requirements change frequently based on user feedback, (3) a large project with significant technical and security risks, and (4) a project where testing and verification are extremely important. For each situation, recommend one most appropriate software development model, explain why it is appropriate, and briefly mention one limitation of the model. Use the columns: Situation, Recommended Model, Why It Is Appropriate, and Key Limitation.

**AI Response**

| Situation | Recommended Model | Why It Is Appropriate | Key Limitation |
|---|---|---|---|
| Stable, clearly defined requirements | Waterfall model | Requirements are unlikely to change, so the project can progress in orderly, sequential phases with clear milestones and documentation | It handles late requirement changes poorly because later phases depend on earlier decisions |
| Startup with requirements that change frequently based on user feedback | Agile model | Agile uses short iterations and frequent feedback to adjust priorities and requirements, allowing the startup to respond quickly to user needs | Frequent changes can reduce predictability and make overall schedules or costs harder to estimate |
| Large project with significant technical and security risks | Spiral model | The Spiral model combines iterative development with repeated risk analysis, prototypes, and review checkpoints, making it suitable for uncertain technical and security areas | It can be expensive and complex to manage because extensive risk assessment and planning are needed |
| Project where testing and verification are extremely important | V-model | The V-model connects each development phase with an associated testing phase, emphasizing early test planning and systematic verification | It is relatively rigid and is not ideal for projects whose requirements are likely to change significantly |

**Reflection**

Choosing a software development model depends primarily on the project's requirements stability, uncertainty, risk, and need for feedback or verification. Stable projects benefit from a sequential model such as Waterfall, while changing requirements favor iterative approaches such as Agile. Projects with major technical or security uncertainty benefit from explicit risk analysis in the Spiral model. When correctness and systematic verification are the highest priorities, the V-model provides strong alignment between development and testing activities.
