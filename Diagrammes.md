# Diagrammes UML
## Diagramme entité relation
```mermaid
erDiagram
    USER ||--o{ CHANTIER : "gère"
    USER ||--o{ TACHE : "assigne"
    USER ||--o{ CLIENT : "gère"
    USER ||--o{ EMPLOYE : "gère"
    USER {
        uuid id_utilisateur PK
        string nom
        string prenom
        string email
        string password
        string role
    }
    CHANTIER ||--o{ TACHE : "comprend"
    CHANTIER {
        uuid id_chantier PK
        string nom
        string adresse
        date date_debut
        date date_fin
        uuid client_id FK
        uuid responsable_id FK
    }
    TACHE }o--|| METIER : "comprend"
    TACHE {
        uuid id_tache PK
        string description
        string statut
        date date_debut
        date date_fin
        uuid chantier_id FK
        uuid employe_id FK
    }
    METIER{
        uuid id_metier PK
        string label
    }
    EMPLOYE ||--o{ CHANTIER : "travaille sur"
    EMPLOYE ||--o{ METIER : "pratique"
    EMPLOYE{
        uuid id_employe PK
        string nom
        string prenom
        bool disponible
        uuid metier_id FK
    }
    CLIENT {
        uuid id_client PK
        string nom
        string adresse
        string telephone
    }
```

## Diagramme de classes
```mermaid
classDiagram
    class USER {
        <<Entity>>
        +uuid id_utilisateur: PrimaryKey
        +string nom
        +string prenom
        +string email
        +string password
        +string role
        +getChantiers(): Chantier[]
        +addChantier(Chantier): void
        +removeChantier(Chantier): void
        +getTaches(): Tache[]
        +assignTache(Tache): void
        +removeTache(Tache): void
        +getClients(): Client[]
        +addClient(Client): void
        +removeClient(Client): void
        +getEmployes(): Employe[]
        +addEmploye(Employe): void
        +removeEmploye(Employe): void
    }

    class CHANTIER {
        <<Entity>>
        +uuid id_chantier: PrimaryKey
        +string nom
        +string adresse
        +date date_debut
        +date date_fin
        +uuid client_id: ForeignKey
        +uuid responsable_id: ForeignKey
        +getTaches(): Tache[]
        +addTache(Tache): void
        +removeTache(Tache): void
        +getManager(): USER
        +setManager(USER): void
        +getClient(): CLIENT
        +setClient(CLIENT): void
    }

    class TACHE {
        <<Entity>>
        +uuid id_tache: PrimaryKey
        +string description
        +string statut
        +date date_debut
        +date date_fin
        +uuid chantier_id: ForeignKey
        +uuid employe_id: ForeignKey
        +getChantier(): CHANTIER
        +setChantier(CHANTIER): void
        +getEmploye(): EMPLOYE
        +setEmploye(EMPLOYE): void
        +getMetier(): METIER
        +setMetier(METIER): void
    }

    class METIER {
        <<Entity>>
        +uuid id_metier: PrimaryKey
        +string label
        +getTaches(): Tache[]
        +addTache(Tache): void
        +removeTache(Tache): void
        +getEmployes(): Employe[]
        +addEmploye(Employe): void
        +removeEmploye(Employe): void
    }

    class EMPLOYE {
        <<Entity>>
        +uuid id_employe: PrimaryKey
        +string nom
        +string prenom
        +bool disponible
        +uuid metier_id: ForeignKey
        +getChantier(): CHANTIER
        +setChantier(CHANTIER): void
        +getMetier(): METIER
        +setMetier(METIER): void
    }

    class CLIENT {
        <<Entity>>
        +uuid id_client: PrimaryKey
        +string nom
        +string adresse
        +string telephone
        +getChantiers(): Chantier[]
        +addChantier(Chantier): void
        +removeChantier(Chantier): void
    }

    USER --> CHANTIER : "gère"
    USER --> TACHE : "assigne"
    USER --> CLIENT : "gère"
    USER --> EMPLOYE : "gère"
    CHANTIER --> TACHE : "comprend"
    EMPLOYE --> CHANTIER : "travaille sur"
    EMPLOYE --> METIER : "pratique"
    TACHE --> METIER : "comprend"
```