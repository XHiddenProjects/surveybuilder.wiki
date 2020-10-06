# Database(SQL)

This is a manual thing you must add your own SQL database source here is how it works. You are going to write this in PHP.

***

# Creating a database

* Click "Add Database" and a popup form will be open.
* Then add a title. This will be stored in "/SurveyBuilder/Builder/db/{YourDatabaseTitle}.php"

# Editing Database

* Click "Edit Database"
* Add {YourDatabaseTitle} (Don't add .php, that will be auto-filled into system)
* Go to the the textarea and start writting your database in php.

### Creating SQL Database

```php
<?php
//Create a db to SQL (Required)
$servername = "{localhost}";
$username = "{username}";
$password = "{password}";

// Create connection
$conn = new mysqli($servername, $username, $password);
// Check connection
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

// Create database
$sql = "CREATE DATABASE {databaseName}";
if ($conn->query($sql) === TRUE) {
  echo "Database created successfully";
} else {
  echo "Error creating database: " . $conn->error;
}

$conn->close();
?>
```
### Creating a Table

```php
<?php
//Create a table (Required)
$servername = "{localhost}";
$username = "{username}";
$password = "{password}";
$dbname = "{dataBase}";

// Create connection
$conn = new mysqli($servername, $username, $password, $dbname);
// Check connection
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

// sql to create table
$sql = "CREATE TABLE {TableName} (
{Enter Data Here}
)";

if ($conn->query($sql) === TRUE) {
  echo "Table {TableName} created successfully";
} else {
  echo "Error creating table: " . $conn->error;
}

$conn->close();
?>
```