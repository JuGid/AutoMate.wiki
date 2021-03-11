## AutoMate events

AutoMate use the design pattern Observer to add modularity. Thanks to this, you can create your own Transformer and register it before running AutoMate or add your own plugin.

## Events order

This is the order events are dispatch when running the simple scenario example :
 
```bash
Event : core:runner:simple:begin
____________________________________________________________
    /\        | |      |  \/  |     | |      
   /  \  _   _| |_ ___ | \  / | __ _| |_ ___ 
  / /\ \| | | | __/ _ \| |\/| |/ _` | __/ _ \ 
 / ____ \ |_| | || (_) | |  | | (_| | ||  __/ 
/_/    \_\__,_|\__\___/|_|  |_|\__,_|\__\___| 
____________________________________________________________
Event : core:step:transform
Go at adresse http://wikipedia.fr
Event : core:step:transform
Create a cookie with cookieName:cookieValue
Event : core:step:transform
Event : core:runner:error
The scenario exit with message : Simple scenario just go and exit
============================================================
[0] The scenario exit with message : Simple scenario just go and exit
============================================================
Event : core:runner:simple:end
Event : core:runner:end:error
```

The event is triggered then execute code and then print the result if everything went good.

## Register your own listener

To register your own plugin , your class MUST implements `Automate\AutoMateListener` 

```php 
<?php

namespace MyNamespace;

use Automate\AutoMateListener;

class MyListener implements AutoMateListener{

    public function onEvent() {
         return AutoMateEvents::RUNNER_ENDS;
         // or
         return [AutoMateEvents::RUNNER_ENDS, AutoMateEvents::RUNNER_WIN];
    }

    public function notify(string $event, $data) : int {
        //some actions...
        //this is an example
        if(is_array($data)) return AutoMateListener::STATE_REJECTED;

        return AutoMateListener::STATE_RECEIVED;
    }
```

and then register it when creating your Automate runner : 

```php
<?php 

require __DIR__.'/../vendor/autoload.php';

use Automate\AutoMate;
use Automate\AutoMateEvents;
use MyNamespace\MyListener;

$configFile = __DIR__.'/config/config-test.yaml';

$autoMate = new AutoMate($configFile);
$autoMate->registerPlugin(new MyListener());
$autoMate->run('simple');
```

## All events

This is all defined events for v0.5.0 : 

```php
class AutoMateEvents 
{
    //When a simple scenario begins
    const RUNNER_SIMPLE_BEGIN = 'core:runner:simple:begin';
    //When a simple scenario ends
    const RUNNER_SIMPLE_END = 'core:runner:simple:end';
    //When a scenario with specification begins
    const RUNNER_SPEC_BEGIN = 'core:runner:spec:begin';
    //When a scenario with specification ends
    const RUNNER_SPEC_END = 'core:runner:spec:end';
    //When runner handle an error
    const RUNNER_ERROR = 'core:runner:error';
    //When runner handle a win
    const RUNNER_WIN = 'core:runner:win';
    //When the runner ends with error(s)
    const RUNNER_ENDS_ERROR = 'core:runner:end:error';
    //When the runner call a transformer
    const STEP_TRANSFORM = 'core:step:transform';
}
```