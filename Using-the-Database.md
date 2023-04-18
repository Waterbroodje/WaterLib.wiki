Almost every plugin needs some sort of database. Most people choose MySQL in this decision, that's why I've made a MySQL module in this library.

# Creating the database 
Creating the database object is really easy. Here's an example. In this example, I'm also using the ConfigFile class in order to get the database credentials from the configuration file. My configuration file looks like this:

`YML
database:
  hostname: localhost
  port: 3306
  database: minecraft
  username: root
  password: password
`

`JAVA
DatabaseProvider databaseProvider = new ConfigFile(this.getConfig()).getDatabaseProvider(); 
QueryBuilder queryBuilder = this.databaseProvider.toQueryBuilder();
`

Then, to connect the database, you can call `databaseProvider.connect()` to start the database connection.

# Retrieving data
Retrieving data is a bit more complex than creating the database object. Below you can find 2 examples of how to update a player table, and how to get the player's coins.

`JAVA
this.queryBuilder.executeUpdate("UPDATE player_profiles SET coins = ? WHERE uuid = ?", value, uuid);
`
