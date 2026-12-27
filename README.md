# Spring Boot practice exam

Practice exercise: clinics, doctors, patients, appointments and students, using Spring Data JPA, an AOP logging aspect and a scheduled task.

## Data model

```mermaid
erDiagram
    Medecin }o--o{ Clinique : "works at"
    Medecin ||--o{ RendezVous : has
    Patient ||--o{ RendezVous : books
```

## Build

```bash
mvn -DskipTests package
```

The database settings are in `src/main/resources/application.properties`. There are no automated tests.
