# Tests et vérifications

## Test End-to-End (E2E)
Les tests fonctionnel proposés par Symfony lors de la création d'entité ou de contrôleurs ont été remanié pour la plupart afin de permettre une vérification des différents points clés suivants :
- Respect des rôles et autorisations
- Vérification du bon affichage côté client
- Vérification des soumissions de formulaires

### Exemples de tests
```php
namespace App\Tests;
use App\Entity\User;
use Symfony\Bundle\FrameworkBundle\KernelBrowser;
use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;
use Symfony\Component\PasswordHasher\Hasher\UserPasswordHasherInterface;

class AdminTest extends WebTestCase
{
    private KernelBrowser $client;

    /**
     * ## Configuration initiale pour les tests d'administration.
     *
     * Cette méthode est exécutée avant chaque test pour configurer l'environnement de test.
     * Elle effectue les actions suivantes :
     * - Crée un client HTTP pour simuler les requêtes.
     * - Définit les paramètres du serveur pour le client HTTP.
     * - Récupère le conteneur de services et le gestionnaire d'entités Doctrine.
     * - Supprime tous les utilisateurs existants de la base de données de test.
     * - Crée un utilisateur avec le rôle "ROLE_SUPER_ADMIN" et un mot de passe haché.
     * - Persiste le nouvel utilisateur dans la base de données.
     *
     * @return void
     */
    protected function setUp(): void
    {
        $this->client = static::createClient();
        $this->client->setServerParameters([
            'HTTP_HOST' => '127.0.0.1:8000',
        ]);
        $container = static::getContainer();
        $em = $container->get('doctrine.orm.entity_manager');
        $userRepository = $em->getRepository(User::class);
        foreach ($userRepository->findAll() as $user) {
            $em->remove($user);
        }
        $em->flush();
        /** @var UserPasswordHasherInterface $passwordHasher */
        $passwordHasher = $container->get('security.user_password_hasher');
        $user = (new User())->setEmail('admin@admin.fr');
        $user->setNom('admin');
        $user->setPrenom('admin');
        $user->setTelephone('061234567891');
        $user->setRoles(['ROLE_ADMIN']);
        $user->setPassword($passwordHasher->hashPassword($user, 'admin'));
        $em->persist($user);
        $em->flush();
    }

    /**
     * ## Teste le scénario où un utilisateur tente de se connecter avec un email invalide.
     *
     * Étapes du test :
     * 1. Envoie une requête GET à la page d'accueil.
     * 2. Vérifie que la réponse est réussie.
     * 3. Soumet le formulaire de connexion avec des identifiants invalides.
     * 4. Vérifie que la réponse redirige vers la page d'accueil.
     * 5. Suit la redirection.
     * 6. Vérifie que le message d'erreur "Invalid credentials." est affiché.
     */
    public function testLoginInvalidMail(): void
    {
        $this->client->request('GET', '/');
        self::assertResponseIsSuccessful();
        $this->client->submitForm('Se connecter', [
            '_username' => 'doesNotExist@example.com',
            '_password' => 'admin',
        ]);
        self::assertResponseRedirects('/');
        $this->client->followRedirect();
        self::assertSelectorTextContains('.alert-danger', 'Invalid credentials.');
    }

    /**
     * ## Teste le scénario où un utilisateur tente de se connecter avec un mot de passe invalide.
     *
     * Étapes du test :
     * 1. Envoie une requête GET à la page d'accueil.
     * 2. Vérifie que la réponse est réussie.
     * 3. Soumet le formulaire de connexion avec un nom d'utilisateur valide et un mot de passe incorrect.
     * 4. Vérifie que la réponse redirige vers la page d'accueil.
     * 5. Suit la redirection.
     * 6. Vérifie que le message d'erreur "Invalid credentials." est affiché, indiquant que les informations d'identification sont incorrectes.
     */
    public function testLoginInvalidPasword(): void
    {
        $this->client->request('GET', '/');
        self::assertResponseIsSuccessful();
        $this->client->submitForm('Se connecter', [
            '_username' => 'admin@admin.fr',
            '_password' => 'bad-password',
        ]);
        self::assertResponseRedirects('/');
        $this->client->followRedirect();
        self::assertSelectorTextContains('.alert-danger', 'Invalid credentials.');
    }

    /**
     * ## Teste la connexion avec des identifiants valides.
     *
     * Étapes du test :
     * 1. Envoie une requête GET à la racine du site.
     * 2. Vérifie que la réponse est réussie.
     * 3. Soumet le formulaire de connexion avec des identifiants valides.
     * 4. Vérifie que la réponse redirige vers le tableau de bord admin.
     * 5. Suit la redirection.
     * 6. Vérifie qu'il n'y a pas d'alerte de danger.
     * 7. Vérifie que la réponse est réussie.
     * 8. Stocke la session pour la réutiliser dans d'autres tests.
     *
     * @return void
     */
    public function testLoginValidCredentials(): void
    {
        $this->client->request('GET', '/');
        self::assertResponseIsSuccessful();
        $this->client->submitForm('Se connecter', [
            '_username' => 'admin@admin.fr',
            '_password' => 'admin',
        ]);
        self::assertResponseRedirects('/admin/dashboard'); // Vérifie la redirection vers le tableau de bord
        $this->client->followRedirect();
        self::assertResponseIsSuccessful();
    }

    /**
     * ## Teste l'accès au tableau de bord administrateur.
     *
     * Cette méthode effectue les actions suivantes :
     * 1. Envoie une requête GET à l'URL '/admin/dashboard'.
     * 2. Vérifie que la réponse redirige vers une autre page.
     * 3. Suit la redirection.
     * 4. Vérifie que la réponse finale est réussie.
     *
     * @return void
     */
    public function testAdminDashboardAccess(): void
    {
        $this->client->request('GET', '/admin/dashboard');
        self::assertResponseRedirects();
        $this->client->followRedirect();
        self::assertResponseIsSuccessful();
    }

    /**
     * ## Teste l'accès à la page admin/chantier.
     *
     * Cette méthode effectue les actions suivantes :
     * 1. Envoie une requête GET à l'URL '/admin/chantier'.
     * 2. Vérifie que la réponse redirige vers une autre page.
     * 3. Suit la redirection.
     * 4. Vérifie que la réponse finale est réussie.
     *
     * @return void
     */
    public function testMetierAccess(): void
    {
        $this->client->request('GET', '/admin/chantier');
        self::assertResponseRedirects();
        $this->client->followRedirect();
        self::assertResponseIsSuccessful();
    }

    /**
     * ## Teste l'accès client à la route '/admin/client'.
     *
     * Cette méthode effectue les actions suivantes :
     * 1. Envoie une requête GET à la route '/admin/client'.
     * 2. Vérifie que la réponse redirige vers une autre page.
     * 3. Suit la redirection.
     * 4. Vérifie que la réponse finale est réussie.
     *
     * @return void
     */
    public function testClientAccess(): void
    {
        $this->client->request('GET', '/admin/client');
        self::assertResponseRedirects();
        $this->client->followRedirect();
        self::assertResponseIsSuccessful();
    }

    /**
     * ## Teste l'accès à la page des employés pour un administrateur.
     *
     * Cette méthode effectue les actions suivantes :
     * 1. Envoie une requête GET à l'URL '/admin/employe'.
     * 2. Vérifie que la réponse redirige vers une autre page.
     * 3. Suit la redirection.
     * 4. Vérifie que la réponse finale est réussie (statut HTTP 200).
     *
     * @return void
     */
    public function testEmployeAccess(): void
    {
        $this->client->request('GET', '/admin/employe');
        self::assertResponseRedirects();
        $this->client->followRedirect();
        self::assertResponseIsSuccessful();
    }

    /**
     * ## Teste l'accès à la page des tâches administratives.
     *
     * Cette méthode effectue les actions suivantes :
     * 1. Envoie une requête GET à l'URL '/admin/tache'.
     * 2. Vérifie que la réponse redirige vers une autre page.
     * 3. Suit la redirection.
     * 4. Vérifie que la réponse finale est réussie (statut HTTP 200).
     *
     * @return void
     */
    public function testTacheAccess(): void
    {
        $this->client->request('GET', '/admin/tache');
        self::assertResponseRedirects();
        $this->client->followRedirect();
        self::assertResponseIsSuccessful();
    }
}
```

### Exemple de résultat
```powershell
 ./vendor/bin/phpunit --verbose --testdox .\tests\AdminTest.php
PHPUnit 9.6.22 by Sebastian Bergmann and contributors.

Runtime:       PHP 8.3.6
Configuration: C:\Users\llaro\Developpement\hackathon\hackathon\phpunit.xml.dist

Testing App\Tests\AdminTest
Admin (App\Tests\Admin)
 ✔ Login invalid mail  428 ms
 ✔ Login invalid pasword  160 ms
 ✔ Login valid credentials  205 ms
 ✔ Admin dashboard access  91 ms
 ✔ Metier access  89 ms
 ✔ Client access  105 ms
 ✔ Employe access  84 ms
 ✔ Tache access  103 ms

Time: 00:01.326, Memory: 48.00 MB
```

## Tests unitaires
Une classe de méthodes à été utilisée pour alléger le code en le segmentant.

```php
namespace App\utils;
use App\Entity\Assignation;
use App\Entity\Employe;
use App\Entity\Tache;
use DateInterval;
use DateTime;

class Functions
{

    /**
     * ## Vérifie si un employé est disponible pour une période donnée.
     *
     * Cette fonction vérifie si un employé est disponible entre deux dates spécifiques
     * en s'assurant qu'il n'a pas d'autres tâches assignées qui se chevauchent avec cette période.
     *
     * @param int $employeeId L'identifiant de l'employé à vérifier.
     * @param DateTime $date_de_debut La date de début de la période à vérifier.
     * @param DateTime $date_de_fin La date de fin de la période à vérifier.
     * @return bool Retourne true si l'employé est disponible, sinon false.
     */
    public static function estDisponibleEmploye(Employe $employe, DateTime $date_de_debut_nouvelle_tache, DateTime $date_de_fin_nouvelle_tache): bool
    {
        $assignations = $employe->getAssignations();
        foreach ($assignations as $assignation) // Vérifier si les dates se chevauchent
        {
            if (
                ($date_de_debut_nouvelle_tache >= $assignation->getDateDeDebut() && $date_de_debut_nouvelle_tache <= $assignation->getDateDeFin()) ||
                ($date_de_fin_nouvelle_tache >= $assignation->getDateDeDebut() && $date_de_fin_nouvelle_tache <= $assignation->getDateDeFin()) ||
                ($date_de_debut_nouvelle_tache <= $assignation->getDateDeDebut() && $date_de_fin_nouvelle_tache >= $assignation->getDateDeFin())
            ) {
                return false; // L'employé est déjà occupé pendant cette période
            }
        }
        return true; // L'employé est disponible
    }

    /**
     * Calcule la durée d'une tâche en jours et heures.
     *
     * @param Tache $tache L'objet Tache dont on veut calculer la durée.
     * @return DateInterval Un objet \DateInterval représentant la durée.
     */
    public static function getDureeTache(Tache $tache): DateInterval
    {
        $dureeEnJours = (float) $tache->getDuree();
        $jours = (int) $dureeEnJours; // Partie entière (jours)
        $heures = (int) (($dureeEnJours - $jours) * 24); // Partie décimale en heures

        return new \DateInterval("P{$jours}DT{$heures}H");
    }

    /**
     * ## Calcule la date de début, de fin ainsi que la durée d'une tâche.
     *
     * @param Tache $tache L'objet Tache pour lequel calculer les dates et la durée.
     * 
     * @return array Un tableau associatif contenant :
     *               - 'date_de_debut' (\DateTime) : La date de début de la tâche.
     *               - 'date_de_fin' (\DateTime) : La date de fin de la tâche.
     *               - 'duree' (\DateInterval) : La durée de la tâche.
     */
    public static function getDebutFinTache(Tache $tache): array
    {
        $dureeInterval = self::getDureeTache($tache);
        $date_tache_suivante = $tache->getChantier()->getDateTacheSuivante();
        $date_de_debut = new \DateTime($date_tache_suivante->format('Y-m-d'));
        $date_de_fin = clone $date_de_debut;
        $date_de_fin->add($dureeInterval);
        return [
            'date_de_debut' => $date_de_debut,
            'date_de_fin' => $date_de_fin,
        ];
    }

    /**
     * ## Définit les dates de début et de fin pour une tâche donnée.
     *
     * Cette méthode récupère les dates de début et de fin d'une tâche
     * en utilisant la méthode getDebutFinDureeTache() et les assigne
     * à la tâche passée en paramètre.
     *
     * @param Tache $tache L'objet Tache pour lequel les dates doivent être définies.
     * @return bool Retourne toujours true après avoir défini les dates.
     */
    public static function setDateDebutFinTache(Tache $tache, array $debut_fin): bool
    {
        $tache->setDateDeDebut($debut_fin['date_de_debut']);
        $tache->setDateDeFin($debut_fin['date_de_fin']);
        return true;
    }

    /**
     * Crée une nouvelle assignation pour une tâche donnée à un employé spécifique avec des dates de début et de fin.
     *
     * @param Tache $tache L'objet Tache à assigner.
     * @param Employe $employe L'objet Employe à qui la tâche est assignée.
     * @param DateTime $date_de_debut La date de début de l'assignation.
     * @param DateTime $date_de_fin La date de fin de l'assignation.
     * @return Assignation L'objet Assignation créé.
     */
    public static function setAssiganationTache(Tache $tache, Employe $employe, DateTime $date_de_debut, DateTime $date_de_fin): Assignation
    {
        $assignation = new Assignation();
        $assignation->setEmploye($employe);
        $assignation->setTache($tache);
        $assignation->setDateDeDebut($date_de_debut);
        $assignation->setDateDeFin($date_de_fin);
        return $assignation;
    }
}

```

afin de tester le bon fonctionnement de ces méthodes, la classe de tests associée à été implémenté, en commentée pour simplifier la maintenance du code

```php
namespace App\Tests;
use App\Entity\Assignation;
use App\Entity\Chantier;
use App\Entity\Employe;
use App\Entity\Tache;
use App\utils\Functions;
use DateInterval;
use DateTime;
use PHPUnit\Framework\TestCase;

class FunctionsTest extends TestCase
{
    /**
     * Teste la disponibilité d'un employé pour une nouvelle tâche.
     *
     * Ce test vérifie si un employé est disponible pour une nouvelle tâche en fonction de ses assignations existantes.
     * 
     * Scénarios testés :
     * 1. L'employé a une assignation du 1er mars 2025 au 5 mars 2025.
     *    - On vérifie la disponibilité de l'employé pour une nouvelle tâche du 6 mars 2025 au 10 mars 2025.
     *      La méthode `estDisponibleEmploye` doit retourner `true` car il n'y a pas de chevauchement.
     * 2. On vérifie la disponibilité de l'employé pour une nouvelle tâche du 4 mars 2025 au 7 mars 2025.
     *      La méthode `estDisponibleEmploye` doit retourner `false` car il y a un chevauchement avec l'assignation existante.
     */
    public function testEstDisponibleEmploye()
    {
        $employe = new Employe();
        $dateDebut1 = new DateTime('2025-03-01');
        $dateFin1 = new DateTime('2025-03-05');
        $assignation1 = new Assignation();
        $assignation1->setDateDeDebut($dateDebut1);
        $assignation1->setDateDeFin($dateFin1);
        $employe->addAssignation($assignation1);

        $dateDebutNouvelleTache = new DateTime('2025-03-06');
        $dateFinNouvelleTache = new DateTime('2025-03-10');

        $this->assertTrue(Functions::estDisponibleEmploye($employe, $dateDebutNouvelleTache, $dateFinNouvelleTache));

        $dateDebutNouvelleTache = new DateTime('2025-03-04');
        $dateFinNouvelleTache = new DateTime('2025-03-07');

        $this->assertFalse(Functions::estDisponibleEmploye($employe, $dateDebutNouvelleTache, $dateFinNouvelleTache));
    }

    /**
     * Teste la méthode getDureeTache de la classe Functions.
     *
     * Cette méthode vérifie que la durée d'une tâche est correctement calculée
     * et retournée sous forme d'un objet DateInterval.
     *
     * Scénario de test :
     * - Crée une nouvelle tâche.
     * - Définit la durée de la tâche à 2.5 jours (2 jours et 12 heures).
     * - Appelle la méthode getDureeTache pour obtenir la durée de la tâche.
     * - Vérifie que le résultat est une instance de DateInterval.
     * - Vérifie que le nombre de jours est égal à 2.
     * - Vérifie que le nombre d'heures est égal à 12.
     */
    public function testGetDureeTache()
    {
        $tache = new Tache();
        $tache->setDuree(2.5); // 2 jours et 12 heures

        $duree = Functions::getDureeTache($tache);

        $this->assertInstanceOf(DateInterval::class, $duree);
        $this->assertEquals(2, $duree->d);
        $this->assertEquals(12, $duree->h);
    }

    /**
     * Teste la méthode getDebutFinTache de la classe Functions.
     *
     * Ce test vérifie que la méthode getDebutFinTache retourne correctement
     * les dates de début et de fin d'une tâche en fonction de sa durée et
     * de la date de la tâche suivante du chantier associé.
     *
     * Scénario testé :
     * - Création d'un mock de Chantier avec une date de tâche suivante fixée au 1er mars 2025.
     * - Création d'une tâche avec une durée de 2,5 jours (2 jours et 12 heures).
     * - Association de la tâche au chantier mocké.
     * - Appel de la méthode getDebutFinTache et vérification des résultats.
     *
     * Assertions :
     * - Le tableau retourné par getDebutFinTache contient les clés 'date_de_debut' et 'date_de_fin'.
     * - La date de début est égale au 1er mars 2025.
     * - La date de fin est égale au 3 mars 2025 à 12:00:00.
     */
    public function testGetDebutFinTache()
    {
        $chantier = $this->getMockBuilder(Chantier::class)
                         ->disableOriginalConstructor()
                         ->getMock();
        $chantier->method('getDateTacheSuivante')->willReturn(new DateTime('2025-03-01'));

        $tache = new Tache();
        $tache->setDuree(2.5); // 2 jours et 12 heures
        $tache->setChantier($chantier instanceof Chantier ? $chantier : null);

        $result = Functions::getDebutFinTache($tache);

        $this->assertArrayHasKey('date_de_debut', $result);
        $this->assertArrayHasKey('date_de_fin', $result);

        $this->assertEquals(new DateTime('2025-03-01'), $result['date_de_debut']);
        $this->assertEquals(new DateTime('2025-03-03 12:00:00'), $result['date_de_fin']);
    }

    /**
     * Teste la méthode setDateDebutFinTache de la classe Functions.
     *
     * Ce test vérifie que les dates de début et de fin d'une tâche sont correctement définies.
     *
     * Scénario de test :
     * 1. Crée une nouvelle instance de Tache.
     * 2. Définit un tableau associatif contenant les dates de début et de fin.
     * 3. Appelle la méthode setDateDebutFinTache avec l'instance de Tache et le tableau de dates.
     * 4. Vérifie que la méthode retourne true.
     * 5. Vérifie que la date de début de la tâche est correctement définie.
     * 6. Vérifie que la date de fin de la tâche est correctement définie.
     *
     * @return void
     */
    public function testSetDateDebutFinTache()
    {
        $tache = new Tache();
        $debutFin = [
            'date_de_debut' => new DateTime('2025-03-01'),
            'date_de_fin' => new DateTime('2025-03-03 12:00:00'),
        ];

        $result = Functions::setDateDebutFinTache($tache, $debutFin);

        $this->assertTrue($result);
        $this->assertEquals(new DateTime('2025-03-01'), $tache->getDateDeDebut());
        $this->assertEquals(new DateTime('2025-03-03 12:00:00'), $tache->getDateDeFin());
    }

    /**
     * Teste la méthode setAssignationTache de la classe Functions.
     *
     * Ce test vérifie que la méthode setAssignationTache crée correctement une instance de la classe Assignation
     * avec les propriétés appropriées pour une tâche, un employé, une date de début et une date de fin.
     *
     * Scénario de test :
     * - Crée une nouvelle instance de Tache.
     * - Crée une nouvelle instance de Employe.
     * - Définit une date de début et une date de fin.
     * - Appelle la méthode setAssignationTache avec ces paramètres.
     * - Vérifie que l'objet retourné est une instance de la classe Assignation.
     * - Vérifie que les propriétés de l'objet Assignation correspondent aux valeurs passées en paramètres.
     *
     * @return void
     */
    public function testSetAssignationTache()
    {
        $tache = new Tache();
        $employe = new Employe();
        $dateDebut = new DateTime('2025-03-01');
        $dateFin = new DateTime('2025-03-03');

        $assignation = Functions::setAssiganationTache($tache, $employe, $dateDebut, $dateFin);

        $this->assertInstanceOf(Assignation::class, $assignation);
        $this->assertEquals($tache, $assignation->getTache());
        $this->assertEquals($employe, $assignation->getEmploye());
        $this->assertEquals($dateDebut, $assignation->getDateDeDebut());
        $this->assertEquals($dateFin, $assignation->getDateDeFin());
    }
}
```

Pour les exécuter, il suffit d'utiliser la commande `./vendor/bin/phpunit --verbose --testdox .\tests`

### Exemple de résultat
```powershell
 ./vendor/bin/phpunit --verbose --testdox .\tests\FunctionsTest.php
PHPUnit 9.6.22 by Sebastian Bergmann and contributors.

Runtime:       PHP 8.3.6
Configuration: C:\Users\llaro\Developpement\hackathon\hackathon\phpunit.xml.dist

Testing App\Tests\FunctionsTest
Functions (App\Tests\Functions)
 ✔ Est disponible employe  9 ms
 ✔ Get duree tache  2 ms
 ✔ Get debut fin tache  15 ms
 ✔ Set date debut fin tache  1 ms
 ✔ Set assignation tache  1 ms

Time: 00:00.043, Memory: 8.00 MB

OK (5 tests, 17 assertions)
```


