For the current set of features, I've concocted this entity relationship diagram to represent the data structure of the sql database.

```mermaid
erDiagram
    USER {
        id uuid PK, UK
        username String UK
        password Hash "Not decided how I'll save this yet"
    }
    CONTENT {
        id uuid PK, UK
        title String
        isPublic Boolean
        isDraft Boolean
        author uuid FK
        creationDate TimeStamp
        updateDate TimeStamp
        type Int
    }
    CO_AUTHOR {
        project_id uuid PK, FK
        user_id uuid PK, FK
    }
    FOLLOW {
        project_id uuid PK, FK
        user_id uuid PK, FK
    }
    PROJECT_CATEGORIES {
        project_id uuid PK, FK
        category_id uuid PK, FK
    }
    CATEGORY_ARTICLES {
        category_id uuid PK, FK
        article_id uuid PK, FK
    }
    LIKES {
        user_id uuid PK, FK
        article_id uuid PK, FK
    }

    USER ||--o{ CO_AUTHOR: ""
    CONTENT ||--o{ CO_AUTHOR: ""

    USER ||--o{ FOLLOW: ""
    CONTENT ||--o{ FOLLOW: ""

    USER ||--o{ LIKES: ""
    CONTENT ||--o{ LIKES: ""

    CONTENT ||--o{ PROJECT_CATEGORIES: ""
    CONTENT ||--o{ PROJECT_CATEGORIES: ""
    CONTENT ||--o{ CATEGORY_ARTICLES: ""
    CONTENT ||--o{ CATEGORY_ARTICLES: ""
```

It looks a bit silly with Mermaid, but the thought is there. :)