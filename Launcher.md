## AutoMate Launcher

You can use the launcher as in functional tests [here](https://github.com/JuGid/AutoMate/blob/207f11c20358e264f09ad5eed54b4deb15a9a1a1/tests/functionnal/tests.php#L71)

### Create the launcher

To create the launcher, just instantiate it and add the scenarios you want to run :

```php
$launcher = new Launcher($configFile);
$launcher->add('tables')
         ->add('alert')
         ->add('frame')
         ->add('delayed-element')
         ->add('slow-loading')
         ->add('form')
         ->add('general')
         ->add('real')
         ->add('set');
```

### Run the launcher

You can now run the launcher by using the run() function : 

```php
$launcher->run();
```

### Print reports

You now have two options : print the report on console or print the report in file.

To print the report on console, just use the ```printReport()``` function : 
```php
$launcher->printReport();
```

To print the report in a file, use the function ```printReportInFile(string $file)``` function : 
```php
$reportFile = __DIR__ . '/reports/report_' . (new DateTime())->format('dmY_His') . '.txt';
$launcher->printReportInfile($reportFile);
```
> You need to create the directory before using this function. AutoMate will not create it for you nor return a specific Exception.