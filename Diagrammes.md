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

## Diagramme Cas d'utilisation


```mermaid
graph LR
    %% Positionner l'Administrateur à gauche
    A[Administrateur] 
    
    subgraph "Système"
        UC0["Se connecter"]
        UC1["Ajouter un utilisateur"]
        UC2["Visualiser le dashboard"]
        UC4["Gérer les employés"]
        UC5["Gérer les chantiers"]
        UC7["Générer un PDF d'un chantier"]
        UC8["Gérer les métiers"]
        UC9["Gérer les clients"]
        UC10["Gérer les tâches"]
    end

    %% Définition de la base de données
    BDD[Base de Données]

    %% Liaisons entre l'Administrateur et les cas d'utilisation
    A -- Se connecter --> UC0
    A -- Ajouter un utilisateur --> UC1
    A -- Visualiser le dashboard --> UC2
    A -- Gérer les employés --> UC4
    A -- Gérer les chantiers --> UC5
    A -- Gérer les métiers --> UC8
    A -- Gérer les clients --> UC9
    A -- Gérer les tâches --> UC10

    %% Dépendances entre cas d'utilisation
    UC0 -.-> UC1
    UC0 -.-> UC2
    UC0 -.-> UC4
    UC0 -.-> UC5
    UC0 -.-> UC8
    UC0 -.-> UC9
    UC0 -.-> UC10

    %% Inclusion entre UC5 et UC7
    UC5 -- "Inclut" --> UC7

    %% Interactions avec la base de données
    UC1 --- BDD
    UC4 --- BDD
    UC5 --- BDD
    UC7 --- BDD
    UC8 --- BDD
    UC9 --- BDD
    UC10 --- BDD
```

## Diagramme de séquences
### CU : Se connecter
```mermaid
sequenceDiagram
    actor Administrateur
    participant System as "Système"
    participant DB as "Base de données"

    Administrateur ->> System : Entrer identifiants
    System ->> DB : Vérifier identifiants dans la base de données
    DB -->> System : Retourner le résultat de la vérification

    alt Identifiants valides
        System ->> Administrateur : Accès autorisé
    else Identifiants invalides
        System ->> Administrateur : Afficher message d'erreur
    end

```
### CU : Ajouter un utilisateur
```mermaid
sequenceDiagram
    actor Administrateur
    participant System as "Système"
    participant DB as "Base de données"

    Administrateur ->> System : Demander l'ajout d'un utilisateur
    System ->> Administrateur : Saisir les informations de l'utilisateur
    Administrateur ->> System : Valider les informations
    System ->> DB : Ajouter l'utilisateur dans la base de données
    DB -->> System : Confirmation de l'ajout
    System -->> Administrateur : Afficher confirmation
```
### CU : Visualiser le dashboard
```mermaid
sequenceDiagram
    actor Administrateur
    participant System as "Système"
    participant DB as "Base de données"

    Administrateur ->> System : Demander affichage du dashboard
    System ->> DB : Récupérer statistiques et informations
    DB -->> System : Données du dashboard
    System -->> Administrateur : Afficher le dashboard

```
### CU : Gérer les employees
```mermaid
sequenceDiagram
    actor Administrateur
    participant System as "Système"
    participant DB as "Base de données"

    Administrateur ->> System : Demander la liste des salariés
    System ->> DB : Récupérer la liste des salariés
    DB -->> System : Retourner la liste des salariés
    System -->> Administrateur : Afficher la liste des salariés

    Administrateur ->> System : Sélectionner une action (Ajouter / Modifier / Supprimer)

    alt Ajouter un salarié
        Administrateur ->> System : Saisir les informations du nouveau salarié
        System ->> DB : Ajouter le salarié
        DB -->> System : Confirmation de l'ajout
        System -->> Administrateur : Afficher confirmation
    else Modifier un salarié
        Administrateur ->> System : Sélectionner un salarié à modifier
        System ->> DB : Charger les informations du salarié
        DB -->> System : Retourner les informations
        Administrateur ->> System : Modifier les informations
        System ->> DB : Mettre à jour le salarié
        DB -->> System : Confirmation de la mise à jour
        System -->> Administrateur : Afficher confirmation
    else Supprimer un salarié
        Administrateur ->> System : Sélectionner un salarié à supprimer
        System ->> DB : Supprimer le salarié
        DB -->> System : Confirmation de la suppression
        System -->> Administrateur : Afficher confirmation
    end


```