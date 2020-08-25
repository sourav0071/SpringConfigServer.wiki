

MySql
---------------
https://remotemysql.com/dashboard.php
userName: skg123456
password: 123456789


Redis
----------
https://console.lambda.store/pages/database/a9f6e479-54c7-4e7c-9d7d-4f59c78e3985


CREATE TABLE productservice.product (
    id int  primary Key auto_increment,
    name varchar(100) NULL,
    price decimal(10, 2) NULL,
    descriptions varchar(255) NULL);

CREATE TABLE productservice.review(
    review_id int primary key auto_increment,
    stars int NULL,
    author varchar(100) NULL,
    body varchar(255) NULL,
    id int NOT NULL);

