# Architecture

The `projects` feature is implemented twice so the two approaches can be compared:

1. **Service-based (anemic model)**: `ProjectsController` -> `ProjectsService` -> TypeORM `Repository<Project>`. All rules live in the service.
2. **Clean architecture style**: `ProjectsWithUseCaseController` -> use cases -> `Project` entity + `IProjectRepository` interface, implemented by `ProjectTypeOrmRepository`.

Only the second version is registered in `ProjectsModule.controllers`; `ProjectsController` and `ProjectsService` stay in the code as the "before" reference (`ProjectsService` is still listed as a provider but is not used by the active controller).

## Layers

```mermaid
flowchart TB
    subgraph Interface["Interface adapters (NestJS)"]
        C[ProjectsWithUseCaseController<br/>POST /projects, GET /projects,<br/>POST /projects/:id/start]
    end
    subgraph Application["Application (use cases)"]
        U1[CreateProjectUseCase]
        U2[FindAllProjectsUseCase]
        U3[StartProjectUseCase]
    end
    subgraph Domain["Domain"]
        E[Project entity<br/>status + start rule]
        I[IProjectRepository]
    end
    subgraph Infra["Infrastructure"]
        R[ProjectTypeOrmRepository]
        DB[(SQLite 'memory')]
    end
    C --> U1 & U2 & U3
    U1 & U2 & U3 --> E
    U1 & U2 & U3 --> I
    R -. implements .-> I
    R --> DB
```

| Layer | Files | Responsibility |
|---|---|---|
| Domain | `entities/project.entity.ts`, `IProjectRepository` in `projects.repository.ts` | `Project` holds its state (`id`, dates, `status`) and its rules. The constructor generates a UUID and, if `started_at` is given, calls `start()`. `start()` rejects projects that are already active, completed or cancelled and sets the status to `active`. |
| Application | `user-cases/*.use-case.ts` | One class per operation with a single `execute()` method. Use cases receive the repository through `@Inject('IProjectRepository')`, so they depend only on the interface. |
| Interface adapters | `projects-with-use-case.controller.ts`, `dto/*.ts` | Map HTTP requests to use case inputs. No business logic. |
| Infrastructure | `ProjectTypeOrmRepository` in `projects.repository.ts`, `app.module.ts` | TypeORM implementation of `create`, `update`, `findAll`, `findById`. SQLite file `memory` with `synchronize: true`. |

## Dependency inversion

`projects.module.ts` binds the interface token to the TypeORM implementation:

```ts
providers: [
  ProjectTypeOrmRepository,
  { provide: 'IProjectRepository', useExisting: ProjectTypeOrmRepository },
  CreateProjectUseCase, FindAllProjectsUseCase, StartProjectUseCase,
]
```

Swapping the persistence (for example an in-memory repository for tests) only requires another class that implements `IProjectRepository` and a different binding for the token.

A pragmatic shortcut remains: the `Project` domain entity is also the TypeORM entity (`@Entity`, `@Column` decorators), so the domain layer is not fully framework-free.

## Request flow: start a project

```mermaid
sequenceDiagram
    participant C as HTTP client
    participant Ctl as ProjectsWithUseCaseController
    participant UC as StartProjectUseCase
    participant Repo as IProjectRepository (TypeORM)
    participant E as Project
    C->>Ctl: POST /projects/:id/start {started_at}
    Ctl->>UC: execute(id, dto)
    UC->>Repo: findById(id)
    Repo-->>UC: Project
    UC->>E: start(started_at)
    E-->>UC: status = active (or throws)
    UC->>Repo: update(project)
    UC-->>Ctl: Project
    Ctl-->>C: 201 Project JSON
```

## Service-based version, for comparison

`ProjectsService.update()` handles start, cancel and finish in one method by checking which date fields are present in the DTO, and repeats the status checks inline. In the use case version the start rule is a method of the entity, so it is reused by both `CreateProjectUseCase` (via the constructor) and `StartProjectUseCase`. Cancel and finish have not been ported to use cases yet.

## Known limitations

- No validation pipe or exception filter: domain errors and `findOneOrFail` failures surface as HTTP 500.
- `StartProjectUseCase` does not `await` `projectRepo.update(project)`, so the response can be sent before the update is persisted and a persistence error would be unhandled.
