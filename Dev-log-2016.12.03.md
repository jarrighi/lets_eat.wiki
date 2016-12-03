Today we:

* Created empty controllers for planned actions on recipe and user resources
* Setup Mongo!
    * Install Mongo (Jules)
    * Install mongo gem and add it to Gemfile
    * Created a json file with the recipe seed data
    * Create a new database(lets_eat) and collection(recipes) in mongo
    * import the seed data to mongo
    * set up db connection in Sinatra app
* rewrite get /recipes to query db instead of using hardcoded data

Next time, we could:

* Figure out BSON/JSON/string/array conversions
* Use mongoid and build a model