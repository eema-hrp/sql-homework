# sql-homework
HW Managing SQL Data
-- A. Create table restaurant
CREATE TABLE restaurant (
id SERIAL PRIMARY KEY,
name VARCHAR (100),
street_address VARCHAR (200),
description TEXT
);


-- B. Create table review
CREATE TABLE review (
    id SERIAL PRIMARY KEY,
    restaurant_id INT REFERENCES restaurant (id
    user_name VARCHAR (50),
    rating INT,
    review_text TEXT,
    review_date DATE)
);


-- C. Insert restaurants
INSERT INTO restaurant (name, street_address, description) VALUES
('Sate Nusantara', 'Jl. Merdeka No.1', 'Traditional Indonesian Satay'),
('Pasta Corner', 'Jl. Sudirman No.22', 'Italian pasta'),
('Burger Bros', 'Jl, Thamrin No.10', 'Premium burgers' );


-- D. Insert reviews
INSERT INTO review (restaurant_id, user_name, rating, review_text, review_date) VALUES
(1, 'Andi', 5, 'Sate enak', '2024-01-10'),
(1, 'Budi', 4, 'Bumbu mantap', '2024-01-11'),
(2, 'Citra', 5, 'Pasta creamy', '2024-01-12'),
(3, 'Dina', 4, 'Burger juicy', '2024-01-13);


-- E. SELECT
SELECT * FROM restaurant;
SELECT * FROM review;


-- F. JOIN
SELECT r.name, rv.user_name, rv.rating
FROM restaurant r
JOIN review rv ON r.id = rv.restaurant_id;


--G. UPDATE
UPDATE restaurant
SET description = 'Best satay in town'
WHERE id = 1;


-- H. DELETE
DELETE FROM review WHERE id = 4 