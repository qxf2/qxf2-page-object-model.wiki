API automation offers a sweet spot between unit testing and GUI automation. Most web applications these days have RESTful interfaces which makes them suitable aspirants for API automation. [Qxf2's Player-Interface pattern based API Framework](https://qxf2.com/blog/easily-maintainable-api-test-automation-framework/) enables creating API automation tests against these RESTful applications. The Framework abstracts over the endpoints using [Endpoints](https://github.com/qxf2/qxf2-page-object-model/blob/master/endpoints/Cars_API_Endpoints.py) layer, the [Interface](https://github.com/qxf2/qxf2-page-object-model/blob/master/endpoints/API_Interface.py) layer collects all endpoint abstractions & the [Player](https://github.com/qxf2/qxf2-page-object-model/blob/master/endpoints/API_Player.py) layer maintains business logic, the [Test](https://github.com/qxf2/qxf2-page-object-model/blob/master/tests/test_api_example.py) communicates with the `Player` layer to run validations. API automation is fast, robust and much easier to maintain than GUI automation.

## Setup ##
Follow these steps to setup your test environment:
>[!NOTE]
>These steps will work on `unix` environments, if you are using `Windows` use relevant commands.

1. Create a  `Python 3.x` virtual environment using `venv` and activate it
```
# Create a virtual environment
python -m venv <virutual_env_location>
# Activate the virtual environment
source <virtual_env_location>/bin/activate
```

2. Install the required `Python` modules using `pip`
```
# Navigate to project root
cd qxf2-page-object-model
# Install modules
python -m pip install -r requirements.txt
```

3. Run the test using `pytest`
```
# Run API test
python -m pytest tests/test_api_example.py
```

## API Automation Framework ##
We created a RESTful app using Flask to sample our API Automation Framework. This app features `/cars`, `/users` & `/register` endpoints. A pictorial depiction of the `Player-Interface` pattern applied against this app will look like this:

![API Automation Framework](https://github.com/user-attachments/assets/c895a46f-8778-42d3-bb14-6380720ccb93)
# Table of Contents #
* [Sample API Application](#Sample-application)
* [Usage Example](#usage-example)
     * [Get set with API test framework ](#get-set-with-api-test-framework)
     * [Write your first api test ](#write-your-first-api-test)
     * [How to run tests](#how-to-run-tests)

##  **Sample API Application**
For Player-Interface layer based API Automation Framework, we have written a [sample API application](https://github.com/qxf2/cars-api) called cars_app.py using Python Flask. In cars_app.py application we have features related to getting car details, adding cars, updating cars, removing cars, registering cars, filtering cars etc. We can make the required REST (GET, POST, PUT, DELETE) API calls to use the features. 
>[!NOTE]
>The Player-Interface API Automation Framework now supports `Async` test scenario execution

##  **Usage Example**
API automation offers a sweet spot between unit testing and GUI automation. Most web applications these days have RESTful interfaces - lending themselves nicely to API automation. At Qxf2, we use the API automation to perform a lot of the test setup activities. API automation is fast, robust and much easier to maintain than GUI automation. The API automation framework is based on object-oriented approach and easier to maintain. 
To get setup with API and run your tests you need to do the following things.

##  **Get set with API test framework**
To get ready with API test Framework, follow the steps as below:

1. Get Cars API code from repository https://github.com/qxf2/cars-api. This can be achieved with command as below:
"git clone https://github.com/qxf2/cars-api.git"
2. Install Flask (web framework) as it is needed to run our cars-api web server using command "pip install flask"
3. Before running the tests, Cars app server should be run in the background with command:"python cars-api/cars_app.py".


For more information related to API testing, you can refer to the links below:
https://qxf2.com/blog/easily-maintainable-api-test-automation-framework/
https://qxf2.com/blog/api-testing-developer-tools/
https://qxf2.com/blog/api-testing-python-mechanize/

##  **Write your first API test**
Here is the sample test script for writing a test for the Cars app we discussed earlier.
```
"""
API Test Cases to Player-Interface pattern based Framework will do the following:
    # Test Case for Adding new car details
    # Test Case to Update newly added car details
"""

import os,sys,time
sys.path.append(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
from endpoints.API_Player import API_Player
from conf import api_example_conf as conf


def test_api_example(api_url='http://127.0.0.1:5000'):
    "Run api test"
    
    try:

        # Create a test object
        test_obj = API_Player(url=api_url)
        expected_pass = 0
        actual_pass = -1

        # set authentication details
        username = conf.user_name
        password = conf.password
        auth_details = test_obj.set_auth_details(username, password)

        # add cars
        car_details = conf.car_details

        result_flag = test_obj.add_car(car_details=car_details,
                                       auth_details=auth_details)
        test_obj.log_result(result_flag,
                            positive='Successfully added new car with details %s' % car_details,
                            negative='Could not add new car with details %s' % car_details)
        
        
        # Update car
        update_car = conf.update_car
        update_car_name = conf.car_name_2
        result_flag = test_obj.update_car(auth_details=auth_details,
                                          car_name=update_car_name,
                                          car_details=update_car)
        test_obj.log_result(result_flag,
                            positive='Successfully updated car : %s' % update_car_name,
                            negative='Couldnt update car :%s' % update_car_name)


        # write out test summary
        expected_pass = test_obj.total
        actual_pass = test_obj.passed
        test_obj.write_test_summary()

    except Exception, e:
        test_obj.write("Exception when trying to run test:%s" % __file__)
        test_obj.write("Python says:%s" % str(e))

    # Assertion
    assert expected_pass == actual_pass
        
if __name__ == '__main__':
    test_api_example()
```

##  **How to run tests**

 Follow below steps to run test_api_example test:

 1. Start the cars application using command "python cars-api/cars_app.py". 
 2. Run the test script "python -m pytest -k api -s"






