# Workflows and data

Extra diagrams for the portfolio website. The system architecture is in the README.

## Data model

Each CMS section has its own MySQL table, managed from its own admin page.

```mermaid
flowchart LR
    subgraph Admin["Admin CMS pages"]
        P1[profile.php] --> T1[(profile)]
        P2[projects.php] --> T2[(projects)]
        P3[skills.php] --> T3[(skills)]
        P4[education.php] --> T4[(education)]
        P5[experience.php] --> T5[(experience)]
        P6[certifications.php] --> T6[(certifications)]
        P7[social_links.php] --> T7[(social_links)]
        P8[settings.php] --> T8[(site_settings)]
        P9[messages.php] --> T9[(contact_messages)]
        LG[login.php] --> T10[(admin_users)]
    end
    T1 & T2 & T3 & T4 & T5 & T6 & T7 & T8 --> IDX[index.php<br/>public portfolio]
```

## Contact form (security steps)

```mermaid
flowchart TB
    A[Visitor submits the contact form] --> B{CSRF token<br/>matches the session?}
    B -- no --> X[Error: refresh and try again]
    B -- yes --> C{Hidden honeypot<br/>field filled?}
    C -- yes, a bot --> Y[Pretend success,<br/>save nothing]
    C -- no --> D[Trim and validate<br/>name, email, subject, message]
    D -- invalid --> Z[Error message]
    D -- valid --> E[PDO prepared statement<br/>INSERT INTO contact_messages]
    E --> F[Success message]
    F --> G[Admin reads it in messages.php]
```

## Admin login (sequence)

```mermaid
sequenceDiagram
    actor Ad as Admin
    participant L as admin/login.php
    participant S as PHP session
    participant DB as MySQL (admin_users)

    Ad->>L: username or email + password + login token
    L->>S: compare token (hash_equals)
    L->>DB: prepared SELECT by identifier
    DB-->>L: password_hash
    L->>L: password_verify()
    L->>S: session_regenerate_id(true)
    L-->>Ad: redirect to dashboard.php
```

## File uploads

```mermaid
flowchart LR
    U[Admin uploads an image<br/>or document] --> S{Size within limit?}
    S -- no --> R[Rejected]
    S -- yes --> M{Real MIME type allowed?<br/>checked with finfo}
    M -- no --> R
    M -- yes --> SV[Saved in uploads/]
```
