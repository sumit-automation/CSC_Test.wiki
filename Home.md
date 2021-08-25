# Welcome to the CSC_Test project!

## Tool/Technology used :
1. Robot Framework as a testing tool
2. Robot Framework-Seleniumlibrary to communicate with browser using keywords
3. BDD format of test cases

## Why Robot Framework?
1. No coding required - faster test creation
2. Selenium library provides all keywords required for testing
3. Detailed log/report

## Description of folders in this project:
1. TestCases - contains test case file (GithubTest.robot) which uses Keywords file as steps
2. Keywords - contains keyword file (Test_Keywords.robot) which has all the keywords required to run the first test. These keywords are reusable for future tests
3. WebObjects - it contains locators.py file where all element-locators are present as variables
4. Results - to contain result logs

## How to run:
1. Install python (3.7 or above)
2. Install Robotframework and Seleniumlibrary using pip command
3. Download the required chromedriver and place it in TestCases directory (or set path of chromedriver in PATH env. variable)
3. Run command: "python -m robot --outputdir ../Results GithubTest.robot"

