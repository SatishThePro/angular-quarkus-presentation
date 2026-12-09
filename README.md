# Building a Full-Stack Web Application with Angular and Quarkus

**Course:** Team Project – IT, Vistula University  
**Topic IDs:** A02 — Angular Frontend with a Java REST Backend; A12 — Quarkus: Building and Deploying a Java REST Application  
**Track:** Basic theoretical presentation (minimum 40 minutes).

## Authors and planned contributions

| Student | ID | Slides | Planned coverage |
| --- | --- | --- | --- |
| Aayrish Sandhu | 78986 | 1–18 | REST contract, Quarkus, CDI, validation, PostgreSQL, testing and deployment |
| Satish Thakur | 78985 | 19–37 | Angular components, services, routing, forms, HTTP, observables, integration, testing and deployment |

Review the contributions against the actual work before publishing.

## Materials and submission links

- Your own GitHub repository: **REPLACE WITH YOUR OWN REPOSITORY URL**
- Shared YouTube recording: **REPLACE WITH THE ACTUAL VIDEO URL AFTER UPLOAD**
- Editable PowerPoint: [presentation.pptx](presentation.pptx) — replace/add direct GitHub file URL for Platon.
- Narration: [narration.md](narration.md)
- Optional viewing PDF: [presentation.pdf](presentation.pdf)

## Learning objectives

Explain the end-to-end HTTP and REST contract, design a layered Quarkus backend with persistent relational data, create an Angular client architecture using components, routes, forms and services, understand asynchronous HTTP interactions, and compare testing, security and deployment choices.

## Outline

1. Foundations and shared task-manager contract (slides 1–6)
2. Quarkus backend, persistence, validation and deployment (slides 7–18)
3. Angular frontend and reactive interactions (slides 19–29)
4. Integration, debugging, testing, deployment, alternatives and conclusion (slides 30–37)

## Timing

The deck contains 6,171 narration words. At roughly 140 words/minute the estimated spoken duration is 44:05; actual recording length must be checked and be at least 40 minutes. Every narrated slide contains speaker notes. The script is a rehearsal aid; review accuracy and adjust delivery before recording.

## Example architecture

```text
Angular browser app  <--- HTTP / JSON --->  Quarkus REST API  <--- JDBC / ORM --->  PostgreSQL
                                             resource
                                                 |
                                              service
                                                 |
                                            repository
```

The task manager illustrates CRUD, a task/category relationship, validation, API errors, filters and deployment concepts. The snippets and UI wireframe are illustrative only; they are not a runnable application or evidence of tests, screenshots of execution or deployment. This theoretical track does not require a working demo. No real data or secrets are included.

### Architecture diagrams

- [System architecture](doc/system-architecture.png)
- [Relational model](doc/relational-model.png)
- [Create-task request flow](doc/create-task-request-flow.png)

## References

- [Course assessment](https://vistula.devlabs.pl/grading/?doc=student-assessment-requirements)
- [Course presentation topics](https://github.com/jakubsitekai/vistula-claude-glm/blob/main/grading/presentation-topics.md)
- [Angular installation](https://angular.dev/installation)
- [Angular components](https://angular.dev/guide/components)
- [Angular DI](https://angular.dev/guide/di)
- [Angular routing](https://angular.dev/guide/routing)
- [Angular reactive forms](https://angular.dev/guide/forms/reactive-forms)
- [Angular HTTP](https://angular.dev/guide/http)
- [Angular HTTP requests](https://angular.dev/guide/http/making-requests)
- [Angular testing](https://angular.dev/guide/testing)
- [Angular deployment](https://angular.dev/tools/cli/deployment)
- [Quarkus getting started](https://quarkus.io/guides/getting-started)
- [Quarkus REST JSON](https://quarkus.io/guides/rest-json)
- [Quarkus CDI](https://quarkus.io/guides/cdi-reference)
- [Quarkus configuration](https://quarkus.io/guides/config-reference)
- [Quarkus datasource](https://quarkus.io/guides/datasource)
- [Quarkus Panache](https://quarkus.io/guides/hibernate-orm-panache)
- [Quarkus validation](https://quarkus.io/guides/validation)
- [Quarkus testing](https://quarkus.io/guides/getting-started-testing)
- [Quarkus native build](https://quarkus.io/guides/building-native-image)
- [Quarkus CORS](https://quarkus.io/guides/security-cors)
- [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)

## Before submission

1. Review the presentation and speaker notes together.
2. Record the full presentation with narration; verify duration and consistency with notes.
3. Upload the recording to YouTube (unlisted is acceptable).
4. Fill in the real recording and repository links; each student publishes a complete copy on their own course account.
5. Individually submit the repository, YouTube and editable PPTX links in Platon. Check lecturer access.

AI-assisted slide and narration preparation; the students are responsible for reviewing accuracy and for the final presentation.
