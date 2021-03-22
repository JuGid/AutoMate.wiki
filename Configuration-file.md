## Structure

This is the detailed configuration file structure : 

```yaml
#Root node
automate: 
  browser:
    #Is required and should not be empty
    default: chrome 
  drivers:
    #Where your browser driver is stored
    #Absolute path is prefered
    chrome:
      #Is required and represent the path to the ChromeDriver itself
      driver : '/.../chromedriver' 
    firefox:
      driver: '/.../gueckodriver'
  scenario:
    #Is required and represent the path to the directory where all scenarios are stored
    folder: '/.../scenario'
  specs:
    #Is required and represent the path to the directory where all specs are stored
    folder: '/.../specs'
  logs:
    #Set to true if you want AutoMate to generate log files (Wins/Fails)
    enable: false
    #Is required and represent the path to the directory where all logs should be stored
    folder: '/.../logs'
  pages:
    #Is required and represent the path to the directory where all your pages are stored
    folder: '/.../pages'
```

