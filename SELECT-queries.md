Currently equivolent is only capable of running SELECT queries.
To do this you can use the Model\User as an example, when creating a new instance of a Model
you run it statically.

**Selecting a user:**

`$user = User::[method]`

**Static methods:**

`User::all()` >>> Runs the following query: 'SELECT * FROM [model_table_name];'.

`User::where($key, $value)` >>> Starts the condition builder and adds WHERE to the query with PDO: '... WHERE $key = $value'.

**Public methods:**

`User::where(...)->andWhere($key, $value)` >>> Adds AND to the query with PDO: '... WHERE ... AND $key = $value'.

`User::where(...)->orWhere($key, $value)` >>> Adds OR to the query with PDO: '... WHERE ... OR $key = $value'.

`User::where(...)->get()` >>> Executes the query and returns all the data as an associative array.

`User::where(...)->first()` >>> Executes the query and returns the first found data as an associative array.
