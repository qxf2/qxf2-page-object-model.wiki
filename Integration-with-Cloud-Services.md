BrowserStack and Sauce Labs are the most popular cloud service providers for running Selenium and Appium tests. Our framework integrates with both. 

## **BrowserStack** 

To run your automated tests using [BrowserStack](https://www.browserstack.com/), you must provide a valid username, access key, and parameter called REMOTE_BROWSER_PLATFROM. These parameters are fetched from the remote_credentials.py configuration file in our framework. You can set REMOTE_BROWSER_PLATFROM to 'BS' to run on BrowserStack as shown below. 

```
#Set REMOTE_BROWSER_PLATFROM TO BS TO RUN ON BROWSERSTACK else
#SET REMOTE_BROWSER_PLATFORM TO SL TO RUN ON SAUCE LABS
REMOTE_BROWSER_PLATFORM = "BS"

USERNAME = "Add your BrowserStack/Sauce Labs username"
ACCESS_KEY = "Add BrowserStack/Sauce Labs accesskey"
```
Refer to our post on [Get started with BrowserStack](https://qxf2.com/blog/browserstack-part1/) if you are new to BrowserStack.

We configured pytest to run tests on BrowserStack by providing fixtures for command line parameters like the browser, the browser version, the operating system, the operating system version. These fixtures are stored in conftest.py file as shown below.

```
@pytest.fixture
def remote_flag():
    "pytest fixture for browserstack/sauce flag"
    return pytest.config.getoption("-M")
```
Every time pytest sees the browser as the test function parameter it executes the pytest fixture which looks if any command line parameter has been provided if no option is given pytest uses the default option that was mentioned when the option was added.

You can follow the step by step guide and the detailed code samples given in our post [How to configure py.test to work with BrowserStack](https://qxf2.com/blog/pytest-and-browserstack/) for configuring py.test to work with BrowerStack.

In case you want to run the test in remote, use command line option '-M' in the py.test. For Example:- If you want to run example test shown above on OS X Yosemite using a Chrome browser use the below command:
```python -m py.test -B chrome -V 50 -P "OS X" -O Yosemite -M y```

In case you want to run the Mobile test with Browserstack.Use the command as below:

```pytest -k test_mobile_bitcoin_price -H 8.0 -I "Google Pixel" -N "/Users/apple/Downloads" -M y```




## **Sauce Labs**

In case you want to run automated tests using [Sauce Labs](https://saucelabs.com/), you can set REMOTE_BROWSER_PLATFROM to 'SL'. You can also configure py.test to run tests on Sauce Labs. You can simply add details like the browser, the browser version, the operating system, the operating system version as command line parameters to py.test. 
```python -m py.test -B chrome -V 50 -M y```. For more details, refer our blog posts Running Selenium automation using Sauce Labs: [Part 1](https://qxf2.com/blog/sauce-labs-part/),[Part 2](https://qxf2.com/blog/running-selenium-automation-using-sauce-labs-part-2/) and [Part 3](https://qxf2.com/blog/running-selenium-automation-using-sauce-labs-part-3/)
