Table of contents:

* [Introduction](#introduction)
    1. [About this document](#about-this-document)
    2. [Overview](#overview)
* [Installation](#installation)
* [Directory Structure of our current templates](#directory-structure-of-our-current-templates)
* [Quick Start Guide](#quick-start-guide)
    1. [Sample Application](#sample-application)
    2. [Usage Example](#usage-example)
       * [How to define the Page Objects](#how-to-define-the-page-objects)
       * [How to write your first test](#how-to-write-your-first-test)
       * [How to locate elements](#how-to-locate-elements)
* [Execution](#execution)    
    1. [How to run tests using pytest](#how-to-run-tests-using-pytest)
* [Integration with Testrail](#integration-with-testrail)
* [Integration with Cloud Services](#integration-with-cloud-services)
    1. [Browserstack](#browserstack)
    2. [Saucelabs](#saucelabs)
* [Integration with CI](#integration-with-ci)
    1. [Jenkins](#jenkins)
    2. [CircleCI](#circleci)  
* [Utilities](#utilities)
    1. [Slack Integration](#slack-integration)
    2. [Wrapit](#wrapit)
          * [Screenshot](#screenshot)
          * [Exception Handler](#exeception-handler)
    3. [Secure Shell(SSH)](#secure-shellssh)
    4. [Gmail](#gmail)

***
#  **Introduction**
## About this document
This document provides step by step guide on components of our automation framework and provides good usage examples which help you get setup with Qxf2 automation framework quickly. This framework is startup-friendly and suitable for early-stage products automation.

## Overview
A Pythonic GUI and API test automation framework to write Selenium, Appium and API tests in Python using the Page Object pattern. It comes with many useful third-party integrations like CircleCI, Jenkins, Slack, Email, TestRail, pytest, Browserstack, Saucelabs etc., and helps you get started with QA automation of mobile(Android and iOS) and web applications quickly. Since it is implemented in one of the popular model known as Page object model, it allows writing robust automation scripts that are maintainable. This repository is developed and maintained by Qxf2 Services (https://qxf2.com). 
***
# **Installation**

a) Install Python 2.x

b) Add Python 2.x to your PATH environment variable

c) If you do not have it already, get pip (NOTE: Most recent Python distributions come with pip)

d) pip install -r requirements.txt to install dependencies

e) Get set up with your browser driver. If you don't know how to, please try:

* For Chrome: https://sites.google.com/a/chromium.org/chromedriver/getting-started

* For Firefox: https://developer.mozilla.org/en-US/docs/Mozilla/QA/Marionette/WebDriver	#Note: Check firefox version & selenium version compatibility before downloading geckodriver.

f) [ADVANCED and OPTIONAL] Update 'conf/remote_credentials.py' if you want to run on BrowserStack/Sauce Labs

g) [ADVANCED and OPTIONAL] In case you have TestRail Integration update the 'conf/testrail.conf' with proper case ids. Also update the 'conf/testrail.env' with url,user,password.

h) [ADVANCED and OPTIONAL] Refer 'utils/post_test_reports_to_slack.py'and add slack incoming webhook url if you want to post the test reports on Slack channel.

i) [ADVANCED and OPTIONAL] Refer 'utils/ssh_util.py'and update the conf/ssh_conf.py with the host, port, username, password, commands if you want to connect and execute commands on remote server.

If your setup goes well, you should be able to run a simple test with this command:

* Chrome: python tests/test_example_form.py -B Chrome

* Firefox: python tests/test_example_form.py -B Firefox

***
# **Directory structure of our current Templates**
```
Project Root
   
   |_ conf: For all configurations and credential files
   
   |_ app: Contains mobile APK file

   |_ endpoints: Contains our Base Mechanize, different End Points, API Player, API Interface

   |_ log: Log files for all tests

   |_ page_objects: Contains our Base Page, different Page Objects, DriverFactory, PageFactory

   |_ screenshots: For screenshots

   |_ tests: Put your tests here

   |_ utils: All utility modules (email_util,TestRail, ssh_util, BrowserStack, Base Logger, post_test_reports_to_slack) are kept in this folder
   
   |_ conftest.py: Configuration file to add different fixtures used in py.test
```

a) **conf** -  All the configurations and credential files are maintained in the .conf file. Each parameter in the conf file is stored as key/value pair. In our framework, we are using conf files for fetching the data and locator values. For example, the details like name, email, phone, and gender are stored in a conf file as shown below.

```
example_conf.py

name = "name"
email = "email"
phone_no = phone_no
gender = "gender"
```
The same details can be fetched from the example_conf.py file using the below code in the test script.
```
import conf.example_conf as conf

name = conf.name
email = conf.email
phone = conf.phone_no
gender = conf.gender
```

b) **log** - While running a test, we may need some information to be logged in the console and a log file. Information could be any detail depending on our project requirement. This information helps us to understand the test steps and any failure/success of the test execution. We have a class called Base_Logging() which wraps around Python's logging module and takes care of logging functionality.

c) **page_objects** - This folder consists of Page Objects that represent a webpage. The Page Object Model makes it easy and quick to modify tests to suit corresponding changes in the GUI. We created a Page object for each page. The test script will interact with the methods defined in these Page objects. For more details about Page Object model refer to 
our blogs on [Page Object Model](https://qxf2.com/blog/page-object-model-selenium-python/) and [Page Object Tutorial](https://qxf2.com/blog/page-object-tutorial/)

d) **tests** - This folder consists of sample test scripts to validate the workflow in the web application. The test is very easy to read and need not be modified in case of any underlying changes to individual pages. The sample tests in the repository would fill the example form in the selenium-tutorial-main page and get redirected to the selenium-tutorial-redirect page when the form is submitted. Any change to the page elements can be handled by updating the locators_conf.py without changing the test script.

***
# **Quick Start Guide**

##  **Sample Application**
The sample application used for this guide is having two web pages, the main web page having some common HTML elements that you will interact and other is a redirect page. 

* [selenium-tutorial-main](https://qxf2.com/selenium-tutorial-main)
* [selenium-tutorial-redirect](https://qxf2.com/selenium-tutorial-redirect)
 
The main web page allows a user to do things:

* Navigate to a specific URL
* Fill text fields 
* Set a dropdown
* Enable/disable a checkbox
* Click a button
* Identify elements without ids
* Hover and click
* Get the text from a table row 
* Get text in a cell of a table

## **Usage Example**
We are going to explain about Page Objects with a very simple test case. You can find the corresponding code in our [GitHub Repository](https://github.com/qxf2/qxf2-page-object-model).

* Goto https://qxf2.com/selenium-tutorial-main
* Fill the example form
* Click on Click me! button

Our sample tests(test_example_form.py) would fill the example form in the selenium-tutorial-main page and get redirected to the selenium-tutorial-redirect page when the form is submitted. Each page of the application to be tested is treated like an Object which has the variables (xpaths) and methods (actions that can be performed on that particular page). 

### **How to define the Page Objects**

The selenium-tutorial-main web page consists of a header, footer, form and table objects. The header and footer objects are common across both the pages. The form and table objects are specific to the webpage. 

We have created Page Objects for the following:

* ```header_object.py``` models the header objects like the logo, the tag-line and the hamburger menu as Page objects. 

* ```footer_object.py``` models the footer objects like menu and copyrights as Page objects.

* ```form_object.py``` models the form on the selenium-tutorial-main page as Page objects. The form consists of some input fields, a drop-down, a checkbox and a button. This script has all the action methods like set_name(), set_phone()etc., to set the corresponding values in the form, which are fetched from the locators using XPath. In this guide, we will be referring to this Page Object only.

* ```tutorial_main_page.py``` models the selenium-tutorial-main page. Since the page consists of a header, footer, form and table objects, we do an import of all the Page Objects.
```
from header_object import Header_Object
from footer_object import Footer_Object
from form_object import Form_Object
from table_object import Table_Object
```

* ```tutorial_redirect_page.py``` models the Page Object for the selenium-tutorial-redirect page.

### **How to write your first test**
Here is the sample test script for setting the name in the Name field of the example form.
```
#The import statements import: standard Python modules,conf,credential files
from page_objects.PageFactory import PageFactory
from utils.Option_Parser import Option_Parser
import conf.example_form_conf as conf
import conf.testrail_caseid_conf as testrail_file

def test_example_form(base_url,browser,browser_version,os_version,os_name,remote_flag,testrail_flag,test_run_id):
    "Run the test"
    try:
	#Initalize flags expected and actual pass are used to keep track of the number of passed and failed
        expected_pass = 0
        actual_pass = -1

        #1. Create a test object and fill the example form.
        test_obj = PageFactory.get_page_object("Main Page",base_url=base_url)

        #2. Setup and register a driver
        start_time = int(time.time())	#Set start_time with current time
        test_obj.register_driver(remote_flag,os_name,os_version,browser,browser_version)

        #3 Get the test details from the conf file
        name = conf.name
        email = conf.email
        phone = conf.phone_no
        gender = conf.gender
 
        #4. Set name in example form
        result_flag = test_obj.set_name(name) 
        test_obj.log_result(result_flag,
                            positive="Name was successfully set to: %s\n"%name,
                            negative="Failed to set name: %s \nOn url: %s\n"%(name,test_obj.get_current_url()))
     except Exception,e:
        print "Exception when trying to run test:%s"%__file__
        print "Python says:%s"%str(e)
    assert expected_pass == actual_pass
```

## **How to locate elements**

We used XPath selector for locating the web elements and stored the locator information in the locators_conf.py file. In the Page Object ```form_object.py```, we are fetching the locators and setting the corresponding values in the set_name() method.

```
form_object.py 

import conf.locators_conf as locators
class Form_Object:
    "Page object for the Form"
    #locators
    name_field = locators.name_field
    email_field = locators.email_field
```

For understanding XPath structure and writing XPath locators, refer to our blog [Getting started with xpaths](https://qxf2.com/blog/getting-started-with-xpaths/)

***
# **Execution**

## **How to run tests**

Below are few sample commands for running tests:

a) ```py.test [options]```

<pre lang='python'>
-s	used to display the output on the screen			E.g: py.test -s (This will run all the tests in the directory and subdirectories)
-U  	used to run against specific URL				E.g: py.test -U http://YOUR_localhost_URL (This will run against your local instance)
-M  	used to run tests on Browserstack/Sauce Lab			E.g: py.test -s -M Y -U https://qxf2.com	
-B all	used to run the test against multiple browser 			E.g: py.test -B all(This will run each test against the list of browsers specified in the conftest.py file,firefox and chrome in our case)
-V/-O	used to run against different browser versions/os versions	E.g: py.test -V 44 -O 8 (This will run each test 4 times in different browser version(default=45 & 44) and OS(default=7 & 8) combination)
-h	help for more options 						E.g: py.test -h
-k      used to run tests which match the given substring expression 	E.g: py.test -k table  (This will trigger test_example_table.py test)
-S	used to post pytest reports on the Slack channel		E.g: py.test -S Y -v > log/pytest_report.log
-n 	used to run tests in parallel					E.g: py.test -n 3 -v (This will run three tests in parallel)
</pre>

b) ```python tests/test_example_form.py``` (can also be used to run standalone test)

c) ```python tests/test_example_form.py -B Chrome``` (to run against chrome)

d) ```python tests/test_api_example.py``` (make sure to run sample cars-api available at qxf2/cars-api repository before api test run)

***

# **Integration with Testrail**

Our framework is configured to report the automation test results to TestRail. It needs to know two things to update a test case result:

* Test run id
* Test case id

We have implemented the 'report_to_testrail' method which when called from the test script with test case id and the test run id parameters will records results in TestRail. You can refer to [TestRail – Get your tests organized](https://qxf2.com/blog/testrail-get-your-tests-organized/) and [Reporting automation results to TestRail using Python](https://qxf2.com/blog/reporting-to-testrail-using-python/) for more details.
***

# **Integration with Cloud Services**
## **Browserstack** 

To run your automated tests using [Browserstack](https://www.browserstack.com/), you must provide a valid username, access key, and parameter called REMOTE_BROWSER_PLATFROM. These parameters are fetched from the remote_credentials.py configuration file in our framework. You can set REMOTE_BROWSER_PLATFROM to 'BS' to run on Browserstack. Refer to our post on [Get started with BrowserStack](https://qxf2.com/blog/browserstack-part1/) if you are new to Browserstack.

We configured py.test to run tests on Browserstack by providing fixtures for command line parameters like the browser, the browser version, the operating system, the operating system version. These fixtures are stored in conftest.py file as shown below.

```
@pytest.fixture
def remote_flag():
    "pytest fixture for browserstack/sauce flag"
    return pytest.config.getoption("-M")
```

You can follow the step by step guide and the detailed code samples given in our post [How to configure py.test to work with BrowserStack](https://qxf2.com/blog/pytest-and-browserstack/) for configuring py.test to work with Browerstack.

In case you want to run the test in remote, use command line option '-M' in the py.test. For Example:- If you want to run example test shown above on OS X Yosemite using a Chrome browser use the below command:
```py.test -B chrome -V 50 -P "OS X" -O Yosemite -M y```

## **Saucelabs**
In case you want to run automated tests using [Saucelabs](https://saucelabs.com/), you can set REMOTE_BROWSER_PLATFROM to 'SL'. You can also configure py.test to run tests on Saucelabs. You can simply add details like the browser, the browser version, the operating system, the operating system version as command line parameters to py.test. 
```py.test -B chrome -V 50 -M y```. For more details, refer our blog posts Running Selenium automation using Sauce Labs: [Part 1](https://qxf2.com/blog/sauce-labs-part/),[Part 2](https://qxf2.com/blog/running-selenium-automation-using-sauce-labs-part-2/) and [Part 3](https://qxf2.com/blog/running-selenium-automation-using-sauce-labs-part-3/)

***
# **Integration with CI**

To setup Continuous Integration using Jenkins and CircleCI, refer to our blog posts
## **Jenkins**
* [Get started with Jenkins](https://qxf2.com/blog/get-started-with-jenkins/)
* [Python unit test integration with Jenkins](https://qxf2.com/blog/jenkins-python/)
* [Bitbucket integration with Jenkins](https://qxf2.com/blog/blog-post-on-how-to-connect-bitbucket-with-jenkins/)
## **CircleCI**
* [Get started with CircleCI](https://qxf2.com/blog/get-started-with-circleci/)
* [CircleCI nightly automation](https://qxf2.com/blog/circleci-nightly-automation/)
***

# **Utilities**
## **Slack Integration**
We created a utility script(post_test_reports_to_slack.py) to post the test reports on Slack channel. You can generate Slack incoming webhook URL by referring our blog [Post pytest test results on Slack](https://qxf2.com/blog/post-pytest-test-results-on-slack/) and use the generated incoming webhook URL in the utility script.

To generate a test report in .txt or .log format, use '> test_report.log' argument in the py.test command:

For Example, To run the test use the command -> ```py.test -v -S Y > pytest_report.log```

## **Wrapit**

Wrappers to hold decorator functions like exception handler, screenshot etc.,

### **Screenshot**

Our framework uses a decorator to take screenshots. These decorators are called before every method in Page Objects. A screenshot folder is created for every test script inside the parent screenshot directory. We use a wrapper @Wrapit._screenshot before a test method to take screenshots. The below code sets the name in the text field predefined with the decorator. 

```
@Wrapit._screenshot
def set_name(self,name):
   "Set the name on the form"
    result_flag = self.set_text(self.name_field,name)
```

### **Exeception Handler**

This is a decorator to capture exceptions. We use a wrapper @Wrapit._exceptionHandler before a test method to handle the exception. The use of this decorator is it throws an exception when an error occurs and prevents tests from failing.

```
 @Wrapit._exceptionHandler
 def goto_menu_link(self,my_link,expected_url_string=None):
     "Navigate to a link: Hover + Click or just Click"
      split_link = my_link.split('>')
```

## **Secure Shell(SSH)**

As part of automation, you may have to sometimes log in to a remote server and perform certain operations. We have written a utility script which will SSH into a remote server and executes SSH commands. We implemented this using Python [Paramiko](http://docs.paramiko.org/en/2.4/) module. All the parameters are read from the ssh_conf.py configuration file. We are reading the parameters like login credentials, key, commands & file paths etc., To use this script, simply fill these parameter details in the conf file and make a call to this script from your tests as shown below. The output variables stdout and stderr can be used for further processing if needed. 

```
#---USAGE EXAMPLES
if __name__=='__main__':
    print "Start of %s"%__file__
     
    #Initialize the ssh object
    ssh_obj = Ssh_Util()

    #Sample code to execute commands
    if ssh_obj.execute_command(ssh_obj.commands) is True:
        print "Commands executed successfully\n"
    else:
        print "Unable to execute the commands"
```

For more details, you can refer to our detail guide "SSH using python Paramiko" for more information. 

## **Gmail**

A simple IMAP util is used to interact with IMAP servers. You can connect to your IMAP host, login to the email, fetch latest messages in the inbox, search for a subject and return the latest unique ids of the emails, fetch the email body for a given uid etc., All the parameters needed for this script are maintained in gmail_conf.py file. 

```
#---EXAMPLE USAGE---
if __name__=='__main__':
    #Fetching conf details from the conf file
    imap_host = conf_file.imaphost
    username = conf_file.gmail_user
    password = conf_file.gmail_app_password

    #Initialize the email object
    email_obj = Email_Util()

    #Connect to the IMAP host
    email_obj.connect(imap_host)
    
    #Login
    if email_obj.login(username,password):
        print "PASS: Successfully logged in."
    else:
        print "FAIL: Failed to login"
```