API automation offers a sweet spot between unit testing and GUI automation. Most web applications these days have RESTful interfaces which makes them suitable aspirants for API automation. [Qxf2's Player-Interface pattern based API Framework](https://qxf2.com/blog/easily-maintainable-api-test-automation-framework/) enables creating API automation tests against these RESTful applications. The Framework abstracts over the endpoints using [Endpoints](https://github.com/qxf2/qxf2-page-object-model/blob/master/endpoints/Cars_API_Endpoints.py) layer, the [Interface](https://github.com/qxf2/qxf2-page-object-model/blob/master/endpoints/API_Interface.py) layer collects all endpoint abstractions & the [Player](https://github.com/qxf2/qxf2-page-object-model/blob/master/endpoints/API_Player.py) layer maintains business logic, the [Test](https://github.com/qxf2/qxf2-page-object-model/blob/master/tests/test_api_example.py) communicates with the `Player` layer to run validations. API automation is fast, robust and much easier to maintain than GUI automation.
<hr>

## Setup ##
Follow these steps to setup your test environment, these steps will work on `unix` environments, if you are using `Windows` use relevant commands.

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

>[!IMPORTANT]
>Please [raise an issue](https://github.com/qxf2/qxf2-page-object-model/issues/new) if these step did not work for you

<hr>

## API Automation Framework ##
We created a [RESTful app using Flask](https://github.com/qxf2/cars-api) to sample our API Automation Framework, this app features `/cars`, `/users` & `/register` endpoints. A pictorial depiction of the `Player-Interface` pattern applied against this app will look like this:

![API Automation Framework](https://github.com/user-attachments/assets/c895a46f-8778-42d3-bb14-6380720ccb93)

The `Test` when run validates the business logic in the `API_Player` file. The `API_Player` file calls upon the `API_Interface` to run supported `HTTP` methods against the endpoints available in the `<endpoint>_API_Endpoints` file.
>[!NOTE]
>The Framework supports creating `synchronous` and `Asynchronous` tests.

#### <ins>Directory Structure</ins> ####
The `endpoints` directory houses the files for API Automation Framework and the test files are present in the `tests` directory.
```
endpoints
|-- API_Interface.py
|-- API_Player.py
|-- Base_API.py
|-- Cars_API_Endpoints.py
|-- Registration_API_Endpoints.py
|-- User_API_Endpoints.py
|-- __init__.py
tests
|-- __init__.py
|-- test_api_async_example.py
|-- test_api_example.py
```

#### <ins>API Automation Test</ins> ####

##### Synchronous #####
Here is a sample  synchronous test we have written for the `Cars-API` app:
```
"""

API EXAMPLE TEST
1. Add new car - POST request(without url_params)
2. Get all cars - GET request(without url_params)
3. Verify car count
4. Update newly added car details -PUT request
5. Get car details -GET request(with url_params)
6. Register car - POST request(with url_params)
7. Get list of registered cars -GET
8. Verify registered cars count
9. Delete newly added car -DELETE request
"""

import os
import sys
import pytest
sys.path.append(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
from endpoints.API_Player import API_Player
from conf import api_example_conf as conf
from conf import base_url_conf
from conftest import interactivemode_flag

@pytest.mark.API
def test_api_example(test_api_obj):
    "Run api test"
    try:
        expected_pass = 0
        actual_pass = -1

        # set authentication details
        username = conf.user_name
        password = conf.password
        auth_details = test_api_obj.set_auth_details(username, password)

        initial_car_count = test_api_obj.get_car_count(auth_details)


        # add cars
        car_details = conf.car_details
        result_flag = test_api_obj.add_car(car_details=car_details,
                                            auth_details=auth_details)
        test_api_obj.log_result(result_flag,
                                positive='Successfully added new car with details %s' % car_details,
                                negative='Could not add new car with details %s' % car_details)



        # Get Cars and verify if new car is added
        result_flag = test_api_obj.get_cars(auth_details)

        result_flag = test_api_obj.verify_car_count(expected_count=initial_car_count+1,
                                                auth_details=auth_details)
        test_api_obj.log_result(result_flag,
                            positive='Total car count matches expected count',
                            negative='Total car count doesnt match expected count')

        # Update car
        update_car = conf.update_car
        update_car_name = conf.car_name_2
        result_flag = test_api_obj.update_car(auth_details=auth_details,
                                            car_name=update_car_name,
                                            car_details=update_car)
        test_api_obj.log_result(result_flag,
                            positive='Successfully updated car : %s' % update_car_name,
                            negative='Couldnt update car :%s' % update_car_name)

        # Get one car details
        new_car = conf.car_name_1
        brand = conf.brand
        result_flag = test_api_obj.get_car(auth_details=auth_details,
                                        car_name=new_car,
                                        brand=brand)
        test_api_obj.log_result(result_flag,
                            positive='Successfully fetched car details of car : %s' % new_car,
                            negative='Couldnt fetch car details of car :%s' % new_car)

        # Register car
        customer_details = conf.customer_details
        result_flag = test_api_obj.register_car(auth_details=auth_details,
                                            car_name=new_car,
                                            brand=brand)
        test_api_obj.log_result(result_flag,
                            positive='Successfully registered new car %s with customer details %s' % (new_car, customer_details),
                            negative='Couldnt register new car %s with cutomer details %s' % (new_car, customer_details))

        #Get Registered cars and check count
        result_flag = test_api_obj.get_registered_cars(auth_details)
        register_car_count = test_api_obj.get_regi_car_count(auth_details)

        result_flag = test_api_obj.verify_registration_count(expected_count=register_car_count,
                                                            auth_details=auth_details)
        test_api_obj.log_result(result_flag,
                            positive='Registered count matches expected value',
                            negative='Registered car count doesnt match expected value')

        # Remove newly added car
        result_flag = test_api_obj.remove_car(auth_details=auth_details,
                                            car_name=update_car_name)
        test_api_obj.log_result(result_flag,
                            positive='Successfully deleted car %s' % update_car,
                            negative='Could not delete car %s ' % update_car)

        # validate if car is deleted
        result_flag = test_api_obj.verify_car_count(expected_count=initial_car_count,
                                                auth_details=auth_details)
        test_api_obj.log_result(result_flag,
                            positive='Total car count matches expected count after deleting one car',
                            negative='Total car count doesnt match expected count after deleting one car')

        # Deleting registered car
        test_api_obj.delete_registered_car(auth_details)

        # test for validation http error 403
        result = test_api_obj.check_validation_error(auth_details)

        test_api_obj.log_result(not result['result_flag'],
                            positive=result['msg'],
                            negative=result['msg'])

        # test for validation http error 401 when no authentication
        auth_details = None
        result = test_api_obj.check_validation_error(auth_details)
        test_api_obj.log_result(not result['result_flag'],
                            positive=result['msg'],
                            negative=result['msg'])

        # test for validation http error 401 for invalid authentication
        # set invalid authentication details
        username = conf.invalid_user_name
        password = conf.invalid_password
        auth_details = test_api_obj.set_auth_details(username, password)
        result = test_api_obj.check_validation_error(auth_details)
        test_api_obj.log_result(not result['result_flag'],
                            positive=result['msg'],
                            negative=result['msg'])

        # write out test summary
        expected_pass = test_api_obj.total
        actual_pass = test_api_obj.passed
        test_api_obj.write_test_summary()

    except Exception as e:
        print(e)
        if base_url_conf.api_base_url == 'http://127.0.0.1:5000':
            test_api_obj.write("Please run the test against https://cars-app.qxf2.com/ by changing the api_base_url in base_url_conf.py")
            test_api_obj.write("OR")
            test_api_obj.write("Clone the repo 'https://github.com/qxf2/cars-api.git' and run the cars_app inorder to run the test against your system")

        else:
            test_api_obj.write("Exception when trying to run test:%s" % __file__)
            test_api_obj.write("Python says:%s" % str(e))

    # Assertion
    assert expected_pass == actual_pass,"Test failed: %s"%__file__

```

The test is named `test_<scenario>.py` and the function is named `test_<scenario>`, this is required for `pytest` to collect and run the test function. A `pytest-marker` is used to mark the test, this sample test is marked `API`, using `python -m pytest -m API` will run this specific test or tests that are marked `API`. It has a `module` doc-string to list the steps validated, running `python -m pytest -m API --collect-only` displays useful information about the test. Finally, the `assert` statement marks the end of the test, it validates if all steps passed.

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






