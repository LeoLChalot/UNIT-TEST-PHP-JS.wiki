# Création de la base de données
## Via doctrine
```powershell
php bin/console doctrine:database:create  edifis_pro
```

# Création des modèles de données (Entity)
```powershell
php bin/console make:entity Metier
php bin/console make:entity Employe
php bin/console make:entity Tache
php bin/console make:entity Chantier
php bin/console make:entity Client
php bin/console make:user
```

## Exemple pour la création du modèle `Employe`
```
php bin/console make:entity Employe
 created: src/Entity/Employe.php
 created: src/Repository/EmployeRepository.php

 Entity generated! Now let's add some fields!
 You can always add more fields later manually or by re-running this command.

 New property name (press <return> to stop adding fields):
 > nom

 Field type (enter ? to see all types) [string]:
 >

 Field length [255]:
 >

 Can this field be null in the database (nullable) (yes/no) [no]:
 > no    

 updated: src/Entity/Employe.php

 Add another property? Enter the property name (or press <return> to stop adding fields):
 > prenom

 Field type (enter ? to see all types) [string]:
 >

 Field length [255]:
 >

 Can this field be null in the database (nullable) (yes/no) [no]:
 >

 updated: src/Entity/Employe.php

 Add another property? Enter the property name (or press <return> to stop adding fields):
 > telephone

 Field type (enter ? to see all types) [string]:
 >

 Field length [255]:
 >

 Can this field be null in the database (nullable) (yes/no) [no]:
 >

 updated: src/Entity/Employe.php

 Add another property? Enter the property name (or press <return> to stop adding fields):
 > est_chef_de_chantier

 Field type (enter ? to see all types) [string]:
 > boolean

 Can this field be null in the database (nullable) (yes/no) [no]:
 >

 updated: src/Entity/Employe.php

 Add another property? Enter the property name (or press <return> to stop adding fields):
 > metier   

 Field type (enter ? to see all types) [string]:
 > relation

 What class should this entity be related to?:
 > Metier

What type of relationship is this?
 ------------ ----------------------------------------------------------------------
  Type         Description
 ------------ ----------------------------------------------------------------------
  ManyToOne    Each Employe relates to (has) one Metier.
               Each Metier can relate to (can have) many Employe objects.

  OneToMany    Each Employe can relate to (can have) many Metier objects.
               Each Metier relates to (has) one Employe.

  ManyToMany   Each Employe can relate to (can have) many Metier objects.
               Each Metier can also relate to (can also have) many Employe objects.

  OneToOne     Each Employe relates to (has) exactly one Metier.
               Each Metier also relates to (has) exactly one Employe.
 ------------ ----------------------------------------------------------------------

 Relation type? [ManyToOne, OneToMany, ManyToMany, OneToOne]:
 > ManyToOne

 Is the Employe.metier property allowed to be null (nullable)? (yes/no) [yes]:
 > no

 Do you want to add a new property to Metier so that you can access/update Employe objects from it - e.g. $metier->getEmployes()? (yes/no) [yes]:
 >

 A new property will also be added to the Metier class so that you can access the related Employe objects from it.

 New field name inside Metier [employes]:
 >

 Do you want to activate orphanRemoval on your relationship?
 A Employe is "orphaned" when it is removed from its related Metier.
 e.g. $metier->removeEmploye($employe)

 NOTE: If a Employe may *change* from one Metier to another, answer "no".

 Do you want to automatically delete orphaned App\Entity\Employe objects (orphanRemoval)? (yes/no) [no]:
 >

 updated: src/Entity/Employe.php
 updated: src/Entity/Metier.php

 Add another property? Enter the property name (or press <return> to stop adding fields):
 >

  Success! 
 
 Next: When you're ready, create a migration with php bin/console make:migration
```

# Application des modifications et migration avec doctrine
```powershell
php bin/console make:migration

php bin/console doctrine:migrations:migrate
```
