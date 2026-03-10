# Staff Feedback Application

This is a small PHP project I built while learning how PHP works with MySQL.
The application allows users to leave feedback about staff members by submitting a message and their name.

## Features

* Submit feedback about staff members
* Store feedback in a MySQL database
* Display previously submitted feedback
* Show the author’s name and the date of submission
* Display a message when no feedback exists

## How It Works

1. The application connects to a MySQL database.
2. It retrieves all feedback records from the `feedback` table.
3. Each feedback entry contains:

   * Feedback message (`body`)
   * Name of the user (`name`)
   * Submission date (`date`)
4. each feedback entry is displayed in a styled card layout.

## Example Code Logic

The application retrieves feedback using PHP and MySQL:

```php
$sql = 'SELECT * FROM feedback';
$result = mysqli_query($conn, $sql);
$feedback = mysqli_fetch_all($result, MYSQLI_ASSOC);
```
## Technologies Used

* **PHP** – server-side scripting
* **MySQL** – database storage
* **HTML** – page structure
* **Bootstrap** – basic styling and layout
  
## Learning Goals

This project helped practice:

* Connecting PHP to a MySQL database
* Fetching and displaying database records
* Using loops to render dynamic content
* Structuring a small PHP application
* Basic UI styling with Bootstrap
  
## Author

I built this project while practicing PHP and MySQL to better understand how data can be stored in a database and displayed dynamically on a webpage.
