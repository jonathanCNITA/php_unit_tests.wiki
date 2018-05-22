Welcome to the php_unit_tests wiki!

## basic command:
Launch the units tests for donation fees:
```bash
./vendor/bin/phpunit --bootstrap vendor/autoload.php tests/Unit/DonationFeeTest.php
```
OR (???)
```bash
./vendor/bin/phpunit --config phpunit.xml --bootstrap vendor/autoload.php tests/Feature/ProjectTest.php
```

launch the Project test (service test):
```bash
./vendor/bin/phpunit --bootstrap vendor/autoload.php tests/Feature/ProjectTest.php
```

## Links
[SQLite In-Memory Database for Unit Tests in Laravel](http://blog.mauriziobonani.com/laravel-sql-memory-database-for-unit-tests/)     
