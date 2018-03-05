Cross browser parallel test execution with BrowserStack is simple. Configuring and integrating your tests to use pytest and BrowserStack should allow to run test in parallel on different browsers.

In our framework, we are going to treat each independent piece of information that BrowserStack requires (e.g.: browser, browser version) as pytest fixtures. Fixtures can be created for the parameters that are being used in the test function. These fixtures can be held in the test file or be held in a special conftest.py file separately. The perk of having fixtures in a conftest.py is that it can be used by my multiple tests.

## Create a conftest.py file
To begin with, create a file called conftest.py and place it in the root directory of your repository or code base. Your root directory is going to be the directory from which you kick off the py.test command.

## Add a command line parameter to conftest.py
```
#Contents of the conftest.py file
def pytest_addoption(parser):
    parser.addoption("-B","--browser",
                      dest="browser",
                      default="firefox",
                      help="Browser. Valid options are firefox, ie and chrome")
```

## Add a fixture to conftest.py
```
@pytest.fixture
def browser():
    "pytest fixture for browser"
    return pytest.config.getoption("-B") #Note how this ties to the newly added command line parameter
```

Everytime pytest sees browser as the test function parameter it executes the pytest fixture which looks if any command line parameter has been provided, if no option is given pytest uses the default option that was mentioned when the option was added.

## How to run a test on Browserstack

You can modify your tests to work well with BrowserStack and pytest. Let us try running an example test to check the browser title and test the form in [Qxf2-selenium-tutorial-page](https://qxf2.com/selenium-tutorial_main) on Browserstack using pytest.

Below snippet is required to get a webdriver and set useful capabilities:
```
#NOTE: This is highly simplified code to make this post illustrative
#We do not use this code at clients
#We use Driver_Factory to return apporpriate drivers within our framework
def get_webdriver(browser,browser_version,platform,os_version):
    "Run the test in browser stack browser stack flag is 'Y'"
    USERNAME = usename #We fetch values from a conf file in our framework we use on our clients
    PASSWORD = accesskey
    if browser.lower() == 'firefox':
        desired_capabilities = DesiredCapabilities.FIREFOX
    if browser.lower() == 'chrome':
        desired_capabilities = DesiredCapabilities.CHROME
    desired_capabilities['os'] = platform
    desired_capabilities['os_version'] = os_version
    desired_capabilities['browser_version'] = browser_version
 
    return webdriver.Remote(command_executor='http://%s:%s@hub.browserstack.com:80/wd/hub'%(USERNAME,PASSWORD),
                            desired_capabilities=desired_capabilities)
```

The get_webdriver method gets the browser,browser_version,platform,os_version sets them as the desired capabilities and returns the appropriate webdriver.
