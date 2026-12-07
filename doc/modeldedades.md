# Model de dades

## Model Entitat Relació E/R

```mermaid
erDiagram
    user ||--o{ post : publica

    user {
        INTEGER id PK
        TEXT username
        TEXT password
    }

    post {
        INTEGER id PK
        INTEGER author_id FK
        TIMESTAMP created
        TEXT title
        TEXT body
        TEXT category
    }
```

Un usuari pot tenir diverses publicacions i cada publicació pertany a un únic usuari.
