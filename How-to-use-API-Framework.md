Welcome to the Cucumber api_framework_GS wiki!

### What framework stand for?
* sending request and viewing responds;
* parse responds and match it with expected results;
* colect and manage your scenarios;
* create suit for any specific feature;
* run independent scenario, suit, several suits, several scenarios, or even all existing scenarios;
* store cookies, or any data genereted by server(user_id) in variable and use it for creating robust and flexible scenarios; 

### About cucumber framework structure.
Cucumber is a software tool that computer programmers use for testing other software. It runs automated tests written in a behavior-driven development (BDD) style. Cucumber is written in the Ruby programming language. Cucumber allows the execution of feature documentation written in business-facing text.

### How to build your first scenario?
Under folder "features" you will find feature files, where all scenario should be stored.
You can create new feature file according to your feature, functionality or area you going to test and store all your scenarios inside. All feature files should be written in Gerkin language, which is quit look like plain English, but has some reserved keyword and simple structure (look at examples).
Example:
Scenario: Add new post as a logged in user               #name of the scenario
    Given a **"POST"** request is made to **"/login"**   #this step accept two parameters: 1st - method(PUT, GET, DELETE, POST) and 2nd parameter is your API endpoint.  
    When these parameters are supplied in URL:
      | email    | vitalii@hotmail.com |
      | password | secret             |
    Then the api call should succeed
    Given a "POST" request is made to "/posts"
    When these parameters are supplied in body:
      | {"content": "test content"} |
    Then the api call should succeed
    And value of "id" is saved in a global variable
    And these response keys should have value:
      | content | test content |