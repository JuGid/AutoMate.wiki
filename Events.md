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

To register your own plugin (for example, your own transformer), your class MUST extends `Automate\Transformer\AbstractTransformer` 

```php 
<?php

namespace MyNamespace;

use Automate\Transformer\AbstractTransformer;

class MyTransformer extends AbstractTransformer {

    /**
     * Get pattern validation for lezhnev74/pasvl library
     * 
     * @link https://github.com/lezhnev74/pasvl
     * @return array
     */
    protected function getPattern() : array;

    /**
     * Transform $this->step into $this->driver actions.
     * 
     */
    protected function transform() : void ;

   /**
    * You can also define a toString method
    */
    public function toString() : string;
}
```

and then register it when creating your Automate runner : 

```php
<?php 

require __DIR__.'/../vendor/autoload.php';

use Automate\AutoMate;
use Automate\AutoMateEvents;
use MyNamespace\MyTransformer;

$configFile = __DIR__.'/config/config-test.yaml';

$autoMate = new AutoMate($configFile);

$autoMate->registerPlugin(AutoMateEvents::STEP_TRANSFORM, new MyTransformer());

$autoMate->run('simple');
```

You could now use your own transformer as defined in the getPattern() method.

> AbstractTransformer already implements AutoMateListener interface. If you want to create your own listerner this is the class you must implements. See Automate\AutoMateListener

## All events

This is all defined events for v0.5.0 : 

```php
class AutoMateEvents {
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