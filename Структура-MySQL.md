Для хранения информации используется следующая БД:

CREATE TABLE films(
    title VARCHAR(200),
    film_year CHAR(4),
    ratio TINYINT UNSIGNED,
    review TEXT,
    is_with_sub BOOLEAN,
    is_in_cinema BOOLEAN,
    is_film BOOLEAN,
    watch_date CHAR(5),
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY) ENGINE MyISAM;