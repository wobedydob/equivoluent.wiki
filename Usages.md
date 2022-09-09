# 📝 Usages
The goal of Equivoluent is to be as easy-to-use as possible, to get started follow the following
steps:

<br>

## 🛫 Getting Started

**Step 1:** Clone this project:
```
git clone https://github.com/wobedydob/equivoluent
```
<br>

**Step 2:** Rename config-sample.php to config.php and enter your information:
```
// site
$site_url = ''; // Url of your site (example.local)
$display_errors = false; // To display errors set to TRUE

// mysql
$db_host = 'localhost'; // Default is localhost update if necessary
$db_name = ''; // Name of your database
$db_user = ''; // Username of database user
$db_password = ''; //Password of database user
```
<br>

**Step 3:** Create a database and a new table.

<br>

## 🚀 Query Usage

Equivoluent has a "[Query](https://github.com/wobedydob/equivoluent/blob/master/lib/classes/Module/Query.php)" object that has all the CRUD (Create, Read, Update & Delete) functionalities.
In other words, SELECT - INSERT - UPDATE - DELETE are all available within the Query module.

The current build for Equivoluent is [0.2.1](https://github.com/wobedydob/equivoluent#-versions) in which you are
able to run basic [SELECT]() - [INSERT]() - [UPDATE]() - [DELETE]() queries.

### ⛔ Currently Not Usable:
The methods within Query are currently protected. I am still figuring out how to properly
implement this.

My goal is that you'd be able to use the Query module separate from Models.
Now the only way to execute any query is with a Model implementation.
Read: [Models]().
