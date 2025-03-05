# Diagramme Cas d'utilisation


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
