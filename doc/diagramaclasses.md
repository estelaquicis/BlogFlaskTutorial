# Diagrama de classes

```mermaid
classDiagram
    class User {
        +int id
        +string username
        -string password
    }

    class Post {
        +int id
        +int author_id
        +datetime created
        +string title
        +string body
        +string category
    }

    User "1" -- "0..*" Post : publica
```

Un usuari pot crear diverses publicacions i cada publicació pertany a un únic usuari.
