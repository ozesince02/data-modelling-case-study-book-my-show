## P1: Database Design & Structure

### 1. Entities and Attributes
To support the 7-day show listing view, the data can be modeled with four core entities:

* **Theater:** The physical cinema location.
  * `theater_id` (PK), `name`, `location`, `city`
* **Movie:** The film being shown.
  * `movie_id` (PK), `title`, `duration_mins`, `language`, `genre`
* **Screen:** A specific hall inside a theater.
  * `screen_id` (PK), `theater_id` (FK), `screen_number`, `total_seats`
* **Show:** A scheduled screening of a movie on a screen.
  * `show_id` (PK), `movie_id` (FK), `screen_id` (FK), `show_date`, `start_time`

### 2. Normalization Check
* **1NF:** All attributes are atomic. A show has one date and one start time, not a list of timings in a single row.
* **2NF:** Each table uses a single-column primary key, so there are no partial dependencies.
* **3NF:** Non-key columns depend only on the primary key of their own table. For example, theater details are stored only in `theaters`, not repeated in `shows`.
* **BCNF:** Every determinant is a candidate key in its table. For example, `screen_id` determines one screen record, and `show_id` determines one show record.

### 3. SQL Table Creation (MySQL)

```sql
CREATE DATABASE IF NOT EXISTS BookMyShowDB;
USE BookMyShowDB;

CREATE TABLE theaters (
    theater_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    location VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL,
    UNIQUE (name, city)
);

CREATE TABLE movies (
    movie_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    duration_mins INT NOT NULL,
    language VARCHAR(50) NOT NULL,
    genre VARCHAR(100) NOT NULL,
    UNIQUE (title, language)
);

CREATE TABLE screens (
    screen_id INT AUTO_INCREMENT PRIMARY KEY,
    theater_id INT NOT NULL,
    screen_number INT NOT NULL,
    total_seats INT NOT NULL,
    CONSTRAINT fk_screens_theater
        FOREIGN KEY (theater_id) REFERENCES theaters(theater_id)
        ON DELETE CASCADE,
    UNIQUE (theater_id, screen_number)
);

CREATE TABLE shows (
    show_id INT AUTO_INCREMENT PRIMARY KEY,
    movie_id INT NOT NULL,
    screen_id INT NOT NULL,
    show_date DATE NOT NULL,
    start_time TIME NOT NULL,
    CONSTRAINT fk_shows_movie
        FOREIGN KEY (movie_id) REFERENCES movies(movie_id)
        ON DELETE RESTRICT,
    CONSTRAINT fk_shows_screen
        FOREIGN KEY (screen_id) REFERENCES screens(screen_id)
        ON DELETE CASCADE,
    INDEX idx_shows_screen_date_time (screen_id, show_date, start_time)
);
```

### 4. Sample Entries

```sql
INSERT INTO theaters (name, location, city) VALUES
('PVR Directors Cut', 'DLF Place', 'Delhi'),
('INOX', 'Select Citywalk', 'Delhi');

INSERT INTO movies (title, duration_mins, language, genre) VALUES
('Inception', 148, 'English', 'Sci-Fi'),
('The Batman', 176, 'English', 'Action'),
('3 Idiots', 170, 'Hindi', 'Drama');

INSERT INTO screens (theater_id, screen_number, total_seats) VALUES
(1, 1, 120),
(1, 2, 150),
(2, 1, 140);

INSERT INTO shows (movie_id, screen_id, show_date, start_time) VALUES
(1, 1, '2026-04-25', '10:00:00'),
(2, 1, '2026-04-25', '14:30:00'),
(3, 2, '2026-04-25', '18:00:00'),
(1, 1, '2026-04-26', '11:00:00'),
(2, 3, '2026-04-25', '19:30:00'),
(3, 3, '2026-04-26', '16:00:00');
```

## P2: Querying for Shows

To list all shows for a given theater on a given date, join the four tables and filter by theater and show date.

```sql
SELECT
    t.name AS theater_name,
    t.city,
    t.location,
    s.show_date,
    s.start_time,
    m.title AS movie_name,
    sc.screen_number
FROM shows s
JOIN movies m ON s.movie_id = m.movie_id
JOIN screens sc ON s.screen_id = sc.screen_id
JOIN theaters t ON sc.theater_id = t.theater_id
WHERE t.name = 'PVR Directors Cut'
  AND s.show_date = '2026-04-25'
ORDER BY s.start_time;
```
