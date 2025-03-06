# La sécurisation de l'application...
Passe par l'utilisation de rôles défini à l'avance.
**Symfony** propose de gérer  certaines règles depuis le fichier `security.yml` de la façon suivante

```yml
security:
  password_hashers:
    Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface: "auto"
  providers:
    app_user_provider:
      entity:
        class: App\Entity\User
        property: email
  firewalls:
    dev:
      pattern: ^/(_(profiler|wdt)|css|images|js)/
      security: false
    main:
      lazy: true
      provider: app_user_provider
      form_login:
        login_path: app_login
        check_path: app_login
        default_target_path: app_dashboard
        enable_csrf: true

      logout:
        path: app_logout
        # where to redirect after logout
        target: app_login

      remember_me:
        secret: "%kernel.secret%"
        lifetime: 604800
        path: /

  access_control:
    - { path: ^/admin/user/superadmin, roles: ROLE_SUPER_ADMIN }
    - { path: ^/superadmin, roles: ROLE_SUPER_ADMIN }
    - { path: ^/admin, roles: [ROLE_SUPER_ADMIN, ROLE_ADMIN] }
    - { path: ^/profile, roles: [ROLE_SUPER_ADMIN, ROLE_ADMIN, ROLE_USER] }

when@test:
  security:
    password_hashers:
      Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface:
        algorithm: auto
        cost: 4 # Lowest possible value for bcrypt
        time_cost: 3 # Lowest possible value for argon
        memory_cost: 10 # Lowest possible value for argon

```

Ici, les rôle de `ROLE_SUPER_ADMIN`, `ROLE_ADMIN` ont été créés.
Le rôle `ROLE_USER` a été configuré pour une implémentation ultérieure

C'est de cette façon que les accès sont gérés avec Symfony