This page present you all command with the associated pattern working with each one.

## All commands (45)

- `alert` [see](#alert)
- `click` [see](#click)
- `close` [see](#close)
- `condition` [see](#close)
- `configuration` [see](#configuration)
- `cookie` [see](#cookie)
- `create` [see](#create)
- `deselect` [see](#deselect)
- `exit` [see](#exit)
- `fill` [see](#fill)
- `form` [see](#form)
- `frame` [see](#frame)
- `get` [see](#get)
- `go` [see](#go)
- `impltm` (IMPLicit Time Out) [see](#impltm-implicit-time-out)
- `isClickable` [see](#isclickable)
- `isNotSelected` [see](#isnotselected)
- `isSelected` [see](#isselected)
- `keyboard` [see](#keyboard)
- `log` [see](#log)
- `loop` [see](#loop)
- `mouse` [see](#mouse)
- `numberOfWindows` [see](#numberofwindows)
- `page` [see](#page)
- `presenceOfAll` [see](#presenceofall)
- `presenceOf` [see](#presenceof)
- `print` [see](#print)
- `reload` [see](#reload)
- `resize` [see](#resize)
- `screenshot` [see](#screenshot)
- `script` [see](#script)
- `select` [see](#select)
- `submit` [see](#submit)
- `textContains` [see](#textcontains)
- `textIs` [see](#textis)
- `textMatches` [see](#textmatches)
- `titleContains` [see](#titlecontains)
- `titleIs` [see](#titleis)
- `titleMatches` [see](#titlematches)
- `urlContains` [see](#urlcontains)
- `urlIs` [see](#urlis)
- `urlMatches` [see](#urlmatches)
- `use` [see](#use)
- `visibilityOfAny` [see](#visibilityofany)
- `visibilityOf` [see](#visibilityof)
- `wajax`(Wait AJAX) [see](#wajax-wait-ajax)

## Details

This part details all pattern to use with example. You can understand how patterns work [here](https://github.com/lezhnev74/pasvl)
### alert

Action on javascript alert

```php
['alert' => [
    'type'=>':string :in("accept", "dismiss", "isPresent", "sendKeys")',
    'value?'=>':string'
]]
```

_Example :_

```yaml
- alert : 
    type: accept
```

```yaml
- alert:
    type: sendKeys
    value: example command
```

### click
Click on the specified element

```php
['click' => [
    ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string']
]
```

_Example :_

```yaml
- click : 
    id: myElement
```
### close

Close the current window

```php
['close' => 'window']
```

_Example :_

```yaml
- close : window
```

### condition

Make a derivation on scenario based on a condition. This condition can be answered by a `Logic` class.

```php
['condition'=> [
    ':string :in("eval","logic")'=>':string',
    'correct'=>['steps'=>':array'],
    'incorrect'=>['steps'=>':array']
    ]
]
```

_Example :_

```yaml
- condition :
    eval: 'true == false'
    correct:
        steps:
            - go: http://youtube.fr
    incorrect:
        steps:
            - go: http://wikipedia.fr
```

### configuration

Change configuration at runtime

```php
['configuration'=>[
        'wait?'=> [
            'for' => ':string :regexp("/(\d)*/")',
            'every'=> ':string :regexp("/(\d)*/")'
        ]
    ]
]
```

_Example :_

```yaml
- configuration:
    wait:
        for: 30
        every: 250
```

### cookie

Create a cookie

```php
['cookie' => [
    'name'=>':string',
    'value'=>':string'
    ]
]
```

_Example :_

```yaml
- cookie:
    name: MyCookieName
    value: MyCookieValue
```

### create

Create a new tab or window and switchTo it

```php
['create' => ':string :in("tab","window")']
```

_Example :_

```yaml
- create: window
```

### deselect

Deselect the element in a <select>

```php
['deselect'=>
    [
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string',
        'type'=>':string :in("checkbox", "radio", "select")',
        'by'=>':string :in("value","index","text","pltext")',
        'value'=>':string or (:number :int)'
    ]
]
```

_Example :_

```yaml
- deselect:
    id: mySelect
    type: select
    by: value
    value: 'Yes'
```

### exit

Exit the scenario and throw an error with the specified message

```php
['exit'=>':string']
```

_Example :_

```yaml
- exit: Scenario exit
```

### fill

Fill the element with text 

```php
['fill' => [
    ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string',
    'with' => ':string',
    'before?' => ':string :in("clear")'
    ]
]
```

_Example :_

```yaml
- fill:
    name: element
    with: AutoMate
```

```yaml
- fill:
    name: element
    with: AutoMate
    before: clear
```
### form

Can submit a specific form
```php
['form'=>[
    ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string',
    'type'=>':string :in("submit")'
]]
```

_Example :_

```yaml
- form:
    id: myForm
    type: submit
```

### frame

Switch to a frame or iFrame

```php
['frame'=>[
    ':string :in("css","xpath","id","class","name","tag","linktext", "pltext") ?'=>':string',
    'index?'=>':number',
    'default?'=>'content'
]]
```

_Example :_

```yaml
- frame:
    id: myIFrame
```

### get

Get a value in an element and store it in Word scope variable with name `varname`. Call it with `{{ world.varname }}`

```php
['get' =>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string',
        'what'=>':string :in("text","attribute")',
        'attribute?'=>':string',
        'varname'=>':string'
    ]
]
```

_Example :_

```yaml
- get:
    id: element
    what: text
    varname: textElement
```

```yaml
- get:
    id: element
    what: attribute
    attribute: data-index
    varname: attributeElement
```

### go

Go to the adress

```php
['go'=>':string :url']
```

_Example :_

```yaml
- go: http://github.fr
```

### impltm (IMPLicit Time Out)

Set up the driver implicit time out.

> Prefer explicit timeout by using `configuration`

```php
['impltm'=>':number']
```

_Example :_

```yaml
- impltm: 40
```

### isClickable

Wait until the element is clickable

```php
['isClickable'=>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string'
    ]
]
```

_Example :_

```yaml
- isClickable:
    id: element
```

### isNotSelected

Wait until the element is not selected

```php
['isNotSelected'=>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string'
    ]
]
```

_Example :_

```yaml
- isNotSelected:
    id: element
```

### isSelected

Wait until the element is selected

```php
['isSelected'=>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string'
    ]
]
```

_Example :_

```yaml
- isSelected:
    id: element
```

### keyboard

Can simulate keyboard actions on active element

```php
['keyboard'=>[
        'event'=> ':string :in("releaseKey","pressKey", "sendKeys")',
        'keys'=> ':any'
    ]
]
```

_Example :_

```yaml
- keyboard:
    event: releaseKey
    keys:
        - key1: 'A'
        - key2: 'M'
```

```yaml
- keyboard:
    event: sendKeys
    keys:
        - key1: 'myKeys'
```

### log

Add a message to the message queue

```php
['log'=>':string']
```

_Example :_

```yaml
- log: the message
```

### loop

Run steps for X times

```php
['loop'=> [
        'repeat'=> ':number',
        'steps'=> ':array'
    ]
]
```

_Example :_

```yaml
- loop:
    repeat: 5
    steps:
        - cookie:
            name: myCookie
            value: myValue
```

### mouse

Can simulate mouse actions

```php
['mouse'=>[
    ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string',
    'event'=> ':string :in("click","doubleClick","mouseDown","mouseUp","mouseMove")'
]]
```

_Example :_

```yaml
- mouse:
    id: element
    event: doubleClick
```

### numberOfWindows

Wait until the number of windows is

```php
['numberOfWindows' => ':number']
```

_Example :_

```yaml
- numberOfWindows: 2
```

### page

Load the page into the PageHandler

```php
['page' => ':string']
```

_Example :_

```yaml
- page: example.index
```

### presenceOfAll

Wait until the presence of all element located

```php
['presenceOfAll'=>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string'
    ]
]
```

_Example :_

```yaml
- presenceOfAll:
    id: myElement
```

### presenceOf

Wait until the presence of a specific element

```php
['presenceOf'=>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string'
    ]
]
```

_Example :_

```yaml
- presenceOf:
    id: myElement
```

### print

Print a text on terminal

```php
['print'=> ':strin']
```

_Example :_

```yaml
- print: 'my text'
```

### reload

Reload the current page

```php
['reload'=>'page']
```

_Example :_

```yaml
- reload: page
```

### resize

Resize the current window

```php
['resize'=>[
        'type'=>':string :in("maximize","fullscreen","size")',
        'size?'=> [
            'width'=>':number',
            'height'=>':number'
        ]
        
    ]
]
```

_Example :_

```yaml
- resize:
    type: maximize
```

```yaml
- resize:
    type: size
    size:
        width: 500
        height: 400
```

### screenshot

Take a screenshot

```php
['screenshot' =>[
        'type'=> ':string :in("all","element")',
        'sname'=>':string',
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement") ?'=>':string'
    ]
]
```

_Example :_

```yaml
- screenshot:
    type: element
    sname: myScreenshot.png
    id: myElement
```

```yaml
- screenshot:
    type: all
    sname: myScreenshot.png
```

### script

Execute the given script

```php
['script'=>':string']
```

_Example :_

```yaml
- script: 'return 0==1;'
```

### select

Select the element

```php
['select'=>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string',
        'by'=>':string :in("value","index","text","pltext")',
        'value'=>':string or (:number :int)'
    ]
]
```

_Example :_

```yaml
- select:
    id: mySelect
    by: index
    value: 0
```

### submit

Fill and submit an element

```php
['submit'=>[
    ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string',
    'text'=>':string'
]]
```

_Example :_

```yaml
- submit:
    id: myElement
    text: 'Automate'
```

### textContains

Wait until text contains the text

```php
['textContains'=>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string',
        'value'=>':string'
    ]
]
```

_Example :_

```yaml
- textContains:
    value: myText
    id: myElement
```

### textIs

Wait until text is the text

```php
['textIs'=>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string',
        'value'=>':string'
    ]
]
```

_Example :_

```yaml
- textIs:
    value: myText
    id: myElement
```

### textMatches

Wait until text matches the text

```php
['textMatches'=>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string',
        'regexp'=>':string'
    ]
]
```

_Example :_

```yaml
- textmatches:
    regexp: '/[a-zA-Z]/'
    id: element
```

### titleContains

Wait until window title contains

```php
['titleContains' => ':string']
```

_Example :_

```yaml
- titleContains: myTitle
```

### titleIs

Wait until window title is

```php
['titleIs' => ':string']
```

_Example :_

```yaml
- titleIs: myTitle
```

### titleMatches

Wait until title matches

```php
['titleMatches' => ':string']
```

_Example :_

```yaml
- titleMatches: '/[a-zA-Z]/'
```

### urlContains

Wait until url contains

```php
['urlContains' => ':string']
```

_Example :_

```yaml
- urlContains: youtube
```

### urlIs

Wait until url is

```php
['urlIs' => ':string']
```

_Example :_

```yaml
- urlIs: https://www.youtube.com
```

### urlMatches

Wait until url matches

```php
['urlMatches' => ':string']
```

_Example :_

```yaml
- urlMatches: 'youtube'
```

### use

Permit to import another scenario. You can use `sub` to import a scenario that is in the current scenario folder. You can use `main` to use the main specified scenario (main.yaml)

```php
['use'=>':string']
```

_Example :_

```yaml
- use: main.scenario
```

```yaml
- use: sub.mySubScenario
```

### visibilityOfAny

Wait until any element is visible

```php
['visibilityOfAny'=>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string'
    ]
]
```

_Example :_

```yaml
- visibilityOfAny:
    id: myElement
```

### visibilityOf

Wait until the element is visible

```php
['visibilityOf'=>[
        ':string :in("css","xpath","id","class","name","tag","linktext", "pltext", "pageElement")'=>':string'
    ]
]
```

_Example :_

```yaml
- visibilityOf:
    id: myElement
```

### wajax (Wait AJAX)

Wait until an ajax function to execute

```php
['wajax'=>':string']
```

_Example :_

```yaml
- wajax: 'return JQuery.active == 1;'
```
