# Python Selenium and Appium test automation framework

Welcome to the qxf2-page-object-model wiki! This document provides step by step guide on components of our automation framework and provides good usage examples which help you get setup with Qxf2 automation framework quickly. This framework is startup-friendly and suitable for early-stage products automation.

## Overview
A Pythonic GUI and API test automation framework to write Selenium, Appium and API tests in Python using the Page Object pattern. It comes with many useful third-party integrations like CircleCI, Jenkins, Slack, Email, TestRail, pytest, Browserstack, Saucelabs etc., and helps you get started with QA automation of mobile(Android and iOS) and web applications quickly. Since it is implemented in one of the popular model known as Page object model, it allows writing robust automation scripts that are maintainable. This repository is developed and maintained by Qxf2 Services (https://qxf2.com). 

# **Table of Contents**

* [Installation](https://github.com/qxf2/qxf2-page-object-model/wiki/Installation)
* [Directory Structure of our current templates](#directory-structure-of-our-current-templates)
* [Quick Start Guide](#quick-start-guide)
    *  [GUI Automation](#gui-automation)
       1. [Usage Example](#usage-example)
          * [How to define the Page Objects](#how-to-define-the-page-objects)
          * [How to write your first test](#how-to-write-your-first-test)
          * [How to locate elements](#how-to-locate-elements)
          * [How to run tests](#how-to-run-tests)
    *  [API Automation](#api-automation)
    *  [APPIUM Automation](#appium-automation)
* [Integration with Testrail](#integration-with-testrail)
* [Integration with Cloud Services](#integration-with-cloud-services)
    1. [BrowserStack](#browserstack)
    2. [Sauce Labs](#sauce-labs)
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