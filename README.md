# Recording Studio Application

A Java console application for managing a recording studio catalog of artists, albums, songs, users, and playlists. It uses JDBC with MySQL-compatible databases and separates console views, business services, and repositories. This project was created for the Programming (Java) NC III course.

## Table of Contents

- [Features](#features)
- [Technology](#technology)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Database](#database)
- [Getting Started](#getting-started)
- [Running the Application](#running-the-application)
- [Use Cases](#use-cases)
- [Design Notes](#design-notes)
- [Troubleshooting](#troubleshooting)
- [Author](#author)

## Features

- Register and log in to an account; passwords are hashed with BCrypt.
- Registering creates a `USER` account. The database also supports `ADMIN` accounts.
- Users can browse active artists, albums, and songs, search songs by title, and manage their playlist.
- Users can add songs to and remove songs from their playlist.
- Admins can create, view, search, update, archive, restore, and permanently delete artists, albums, songs, playlists, and users.
- Search is available for artists, albums, songs, playlists, and usernames in their management menus.
- Archives are supported for all five catalog/account entities; archived records can be restored.
- Update prompts allow pressing Enter to retain the current value. Destructive delete prompts require Y/N confirmation.
- Repository SQL uses JDBC prepared statements.

## Technology

| Area | Technology |
| --- | --- |
| Language | Java 21 |
| Database | MySQL-compatible database (schema exported from MariaDB 10.4) |
| Data access | JDBC, MySQL Connector/J 9.7.0 |
| Password hashing | jBCrypt 0.4 |
| Build tool | Maven |
| IDE | IntelliJ IDEA (recommended) |

## Architecture

The application uses a three-tier flow, wired in `App.java` with constructor injection:

```text
Console input/output
        |
        v
Views (menus and prompts)
        |
        v
Services (validation and application rules)
        |
        v
Repositories (JDBC and SQL)
        |
        v
MySQL / MariaDB
```

The `model` package contains the application entities, and `config.DbConnection` provides database connections. Repository and service interfaces have concrete implementations.

## Project Structure

```text
RecordingStudioApplication/
|-- database/
|   `-- studio_db.sql
|-- pom.xml
`-- src/main/java/com/joysistvi/recordingapp/
    |-- App.java
    |-- config/       (DbConnection.java)
    |-- model/        (Album, Artist, Playlist, Song, User)
    |-- repository/   (interfaces and implementations for each entity)
    |-- service/      (interfaces and implementations for each entity)
    |-- view/         (interactive views used by App.java)
    `-- cliview/      (parallel view classes, currently unused)
```

`App.java` currently wires the classes from `view`. The parallel `cliview` package is present in the source tree but is not used by the application entry point.

## Database

The SQL dump is [database/studio_db.sql](database/studio_db.sql). It defines the `studio_db` schema and includes sample artists, albums, songs, and user records. Create the database before importing the dump; the SQL file does not create or select the database itself.

| Table | Main columns and relationships |
| --- | --- |
| `artists` | `id`, `name`, `is_archived` |
| `albums` | `id`, `name`, `year`, `artist_id` (FK), `is_archived` |
| `songs` | `id`, `title`, `genre`, `length` (text such as `3:33`), `album_id` (FK), `is_archived` |
| `users` | `id`, unique `username`, BCrypt `password`, unique `email`, `role`, `is_archived` |
| `playlists` | `id`, `name`, `user_id` (unique FK), `is_archived` |
| `playlist_songs` | `playlist_id`, `song_id` (composite primary key; both foreign keys cascade on delete) |

An artist can have many albums, and an album can have many songs. A user can own at most one playlist because `playlists.user_id` is unique. Playlists and songs have a many-to-many relationship through `playlist_songs`.

## Getting Started

### Prerequisites

- JDK 21
- Maven 3.8 or later, or Maven support in IntelliJ IDEA
- A running MySQL or MariaDB server

### 1. Get the project

```bash
git clone https://github.com/moiseskeralvarez-dev/b526-csp1-alvarez-moisesk.git
cd b526-csp1-alvarez-moisesk
```

### 2. Create and import the database

In MySQL Workbench, create the database and select it before importing `database/studio_db.sql`:

```sql
CREATE DATABASE studio_db;
USE studio_db;
```

Then run the SQL dump in that database. With the MySQL command-line client, from the project root:

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS studio_db;"
mysql -u root -p studio_db < database/studio_db.sql
```

The dump includes sample records, including a user with the `ADMIN` role. It does not provide a documented plaintext password for that account. Register an account in the app and promote it with SQL if you need an admin login:

```sql
UPDATE users SET role = 'ADMIN' WHERE username = 'your_username';
```

### 3. Configure the database connection

Edit `src/main/java/com/joysistvi/recordingapp/config/DbConnection.java` to match your local server:

```java
private final static String URL = "jdbc:mysql://localhost:3306/studio_db";
private final static String USERNAME = "root";
private final static String PASSWORD = "";
```

The checked-in connection currently uses the local `root` account with an empty password. Change these values for your environment. Do not commit real database credentials.

### 4. Compile

From the project root:

```bash
mvn clean compile
```

## Running the Application

Open the project in IntelliJ IDEA, allow Maven to load the dependencies, and run `src/main/java/com/joysistvi/recordingapp/App.java`. The app uses the terminal for input and output.

The Maven project does not currently configure an executable or shaded JAR plugin. Run it from the IDE unless you configure a launch classpath for the Maven dependencies.

## Use Cases

### User

- Register and log in.
- Browse active artists, albums, and songs.
- Search songs by title.
- Manage the user's playlist and add or remove songs.

### Admin

- Manage artists, albums, songs, playlists, and user accounts.
- Search, update, archive, restore, or permanently delete those records.

The application decides which dashboard to show from the logged-in user's `role` value. Registration always assigns the `USER` role; an admin role must be assigned separately.

## Design Notes

- Data access is organized behind repository interfaces and implementations.
- Services hold validation and application operations; views handle terminal prompts and display.
- BCrypt hashes passwords during registration and verifies them at login.
- Archive flags preserve records while hiding them from active catalog listings; permanent delete operations are also available in admin menus.
- Song length is stored as text, for example `3:33`.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| `Unknown database 'studio_db'` | Create `studio_db`, then import `database/studio_db.sql` into it. |
| `Access denied for user` | Check `USERNAME` and `PASSWORD` in `DbConnection.java`. |
| Communications link failure | Start the MySQL/MariaDB server and confirm the host and port in the JDBC URL. |
| `No suitable driver` | Let Maven import `mysql-connector-j`; run the project through IntelliJ with the Maven dependencies loaded. |
| `mvn` is not recognized | Install Maven or use IntelliJ's bundled Maven. |

## Author

**Moises Ker C. Alvarez**
Programming (Java) NC III, Joysis Tech Voc Inc.

## Acknowledgements

Course instructor: Jareth Ronquillo, Joysis Tech Voc Inc.
