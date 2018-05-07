Our framework is configured to report the automation test results to TestRail. It needs to know two things to update a test case result:

* Test run id
* Test case id

We have implemented the 'report_to_testrail' method which when called from the test script with test case id and the test run id parameters will records results in TestRail. You can refer to our blogs for more details.
* [TestRail – Get your tests organized](https://qxf2.com/blog/testrail-get-your-tests-organized/) 
* [Reporting automation results to TestRail using Python](https://qxf2.com/blog/reporting-to-testrail-using-python/) 