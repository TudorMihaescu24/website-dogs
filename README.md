# Website Dogs

A website about dog breeds, written in Romanian. It has an alphabetical breed index with a page for every breed, a dog name generator and a contact form.

![Home page](docs/screenshots/home.jpg)

It was one of my first web projects (2023), built with HTML, CSS, jQuery and PHP with a MySQL database.

## Features

- Breed index (`rase.html`) linking to one page per breed in `Subpagini/`.
- Dog name generator (`generator_caini.php`): pick a starting letter and a rating, and it pulls random matching names from the database. If you leave the fields empty, it picks them at random.
- Contact form that stores the visitor's name, email, dog breed, gender and feedback in MySQL.
- Page loader animation and a bark sound effect.

The breed and name data is in `Db/` as CSV, XLSX and XML (with an XSD schema).

## Running it

1. Install a local PHP + MySQL stack such as XAMPP.
2. Create a database called `site_caini` with a `nume` table (import `Db/dog-names-1.csv`) and a `contact` table.
3. Copy the folder into the server's document root and open `http://localhost/website-dogs/acasa.html`.
