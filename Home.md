Welcome to the php_unit_tests wiki!

## basic command:
Launch the units tests for donation fees:
```bash
./vendor/bin/phpunit --bootstrap vendor/autoload.php tests/Unit/DonationFeeTest.php
```

launch the Project test (service test):
```bash
./vendor/bin/phpunit --bootstrap vendor/autoload.php tests/Feature/ProjectTest.php
```

## Links
[SQLite In-Memory Database for Unit Tests in Laravel](http://blog.mauriziobonani.com/laravel-sql-memory-database-for-unit-tests/)     

---

## Tests for later

```php
<?php

namespace Tests\Feature;

use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

class ProjectTest extends TestCase
{
    use \Illuminate\Foundation\Testing\DatabaseMigrations;
    /**
     * A basic test example.
     *
     * @return void
     */
    public function testBasicTest()
    {
        $response = $this->get('/');
        $response->assertStatus(200);
    }

    public function testProjectRoute()
    {
        $response = $this->get('/projects');
        $response->assertStatus(200);
    }


    public function testPresenceOfH1InProjects()
    {
        $response = $this->get('/projects');
        $toSearch = "<h1>Liste des projets</h1>";
        $response->assertSee($toSearch);
    }


    /**
     *  TEST AVEC LES DATA DU SEEDER
     */

    /*
    // Test du de la presence d'un projet
    public function testAProjectRoute()
    {
        $response = $this->get('/project/show/1');
        $response->assertStatus(200);
    }

    
    // Test du de la presence d'un Titre dans un projet
    public function testPresenceOfH1InProject()
    {
        $response = $this->get('/project/show/1');
        $toSearch = '<h1>';
        $response->assertSee($toSearch);
    }

    */

    /**
     *  TEST AVEC LES DATAS DU FACTORY POUR PROJECT
     */

    public function testPresenceOfH2InProjects()
    {
        $project = factory(\App\Project::class, 100)->create()->random();
        $response = $this->get('/projects');
        $toSearch = '<h2>' . $project->title . '</h2>';
        $response->assertSee($toSearch);
    }

    public function testPresenceOfH1InProjectFactory()
    {
        $project = factory(\App\Project::class)->create();
        $response = $this->get('/project/show/'. $project->id);
        $toSearch = '<h1>' . $project->title . '</h1>';
        $response->assertSee($toSearch);
    }
}
```