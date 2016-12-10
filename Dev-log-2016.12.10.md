Today we :


* Decided to get our tests set up 
* We added a Cucumber feature to access our root endpoint '/'
* We played around with Webrat and Cucumber, and then realized that Capybara might be a better tool
* We used the Cucumber-Sinatra gem to initialize Cucumber scaffolding
* We moved all of our Sinatra methods to a Recipe class
* We used Cucumber, Capybara, and RSpec
* We modified the scenario for the root endpoint to use a web_steps.rb helper methods
* We made the Then step fail for the first scenario
* We modified the text for the root endpoint so that it matched the Then step in the test scenario
* We made the test pass - Hooray!!!

Next time, we could:

* Flesh out the '/recipes' scenario in the GET requests feature
* Set up mongoid  
* Import seed data if necessary
* Build a Recipe model to access recipes from the database
* Use the Recipe model in the /recipes endpoint to get recipe data from the database




