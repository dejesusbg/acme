<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="280" alt="acme">
  </picture>
</h1>

<p align="center"><b>School elections, without paper.</b><br>Students vote on a computer, and the results count themselves.</p>


ACME runs the election of a school's student government, from the list of candidates to the final charts. It's in Spanish.

## Who does what

- **Students** choose a candidate for each position (*personero* and *contralor*), or vote blank.
- **Jurors** check who each student is, and let them vote.
- **Witnesses** watch that everything goes well.
- **The admin** adds the students, grades, groups, tables and candidates.

## Get ACME

You need [XAMPP](https://www.apachefriends.org), which is free. Then:

1. Download the project into XAMPP's `htdocs` folder. **The folder has to be called `acme`:**

   ```sh
   git clone https://github.com/dejesusbg/acme-voting.git acme
   ```

2. Open XAMPP, and start **Apache** and **MySQL**.
3. Open [localhost/phpmyadmin](http://localhost/phpmyadmin), and create a database called `acme`.
4. Choose it, go to **Import**, and pick the file `sql/acme.sql`. It comes with made-up students.
5. Open [localhost/acme](http://localhost/acme).

Students, jurors and witnesses sign in with their email and password. You can find them in the `usuario` table.

**To sign in as the admin,** open [localhost/acme/views/auth?auth=true&id=1](http://localhost/acme/views/auth?auth=true&id=1). The app is meant to email you that link, but the
email password in the code is made up, so nothing arrives.

## How to vote

1. **The student goes to their table.**
2. **A juror finds them** and clicks **Permitir**.
3. **The student signs in, chooses, and clicks Votar.** They can only do it once.
4. **Everyone sees the results** in charts.

## Is it safe?

It's good for learning, or for a demo. Don't use it for a real election as it is:

- Votes are saved without the name of who voted. That part is right.
- Passwords are saved as they were typed, so anyone with the database can read them.
- The admin's link only has a number in it, so anyone who guesses it can get in.
- The results can be seen before voting ends.

## Questions

**Can I use another folder name?** Yes. Change it in `.htaccess` (`RewriteBase /acme/`) and in the first lines of `index.php` (`$name = 'acme'`).

**Can I use another database name, or a password?** Yes, in `config.json`. XAMPP's user is `root`, with no password.

**How do I make the emails work?** Put your own Gmail address and [app password](https://support.google.com/accounts/answer/185833) in `controllers/action/serv_mail.php`, and don't upload it.
Then change `192.168.18.180` to your computer's address in `views/templates/mail_auth.php` and `mail_forgot.php`.

**Why do I get a blank page or an error?** Check that MySQL is running, and that the database is called the same as in `config.json`.

## Want to help?

The screens are in `views`, what they do is in `controllers`, and the database is in `models` and `sql`. Saving passwords properly would be a great first
change. [Open an issue](https://github.com/dejesusbg/acme-voting/issues) or send a pull request.

The look comes from [md3](https://github.com/dejesusbg/md3) · [MIT license](LICENSE)
