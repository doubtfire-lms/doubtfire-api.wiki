# How do I populate the database with test data?

Run the database population rake task:

```
$ rake db:populate
```

If your database schema is out of date, you may need to run the migrate command as first:

```
$ rake db:migrate
$ rake db:populate
```

You will be prompted to do an extensive populate. This essentially simulates student's progress by signing off some tasks and making the population more extensive. Not necessary but is useful for playing around with visualisations.

# How do I log in?

After [populating](#how-do-i-populate-the-database-with-test-data) Doubtfire, all passwords are set to `password`.

Useful usernames are:

- Administrator users:
  - `acain`
  - `cwoodward`
- Convenor users:
  - `acummaudo`
  - `rwilson`
- Tutor users:
  - `angusmorton`
  - `cliff`
- Student users:
  - `student_0`
  - `student_1`