# Allotment database

'''sql
DROP DATABASE IF EXISTS allotment_crops;
CREATE DATABASE allotment_crops;
USE allotment_crops;

-- Create crops table
CREATE TABLE crops (
    `crop_id` INT PRIMARY KEY AUTO_INCREMENT,
    `crop_name` VARCHAR(30) NOT NULL UNIQUE,
    `crop_quantity` INT DEFAULT 0,
    `crop_plant_date` DATE DEFAULT NULL,
    `crop_harvest_date` DATE DEFAULT NULL
);
'''