## Dictionnaire des données
Retrouvez toute la documentation sur la conception du projet ici.

DATA DICTIONNARY

ENTITY : Users

| Attribute       | Type    | Length/Precision   | Required    | Example                                 |
|:---------------:|:-------:|:------------------:|:-----------:|:---------------------------------------:|
| Email| Text    | 200                | yes         | exemple@gmail.com                                 |
| Nickname| Text    | 200                | no         | Jenifer                                    |
| Password | Text    | 255                 | yes         |     $2a$12$Eot6uSrWvDJRj5srcCNUoe.nlqY/UaFrzpUKDv9A6jo2RWpnsD30e                        |

ENTITY : Activities

| Attribute       | Type    | Length/Precision   | Required    | Example                                 |
|:---------------:|:-------:|:------------------:|:-----------:|:---------------------------------------:|
| Activity name| Text    | 200                | yes         | Lire des livres                                 |
| Description| Text    | 2000                | no         | Lire quelques pages d’un livre                                    |
| Is positive | Boolean|               | yes         |     True                       |


ENTITY : Tracking log

| Attribute       | Type    | Length/Precision   | Required    | Example                                 |
|:---------------:|:-------:|:------------------:|:-----------:|:---------------------------------------:|
| Tracked date | Date    | | yes         |  2025-07-16                               |
| Done| Boolean|               | yes         |     True                       |


ENTITY : Roles

| Attribute       | Type    | Length/Precision   | Required    | Example                                 |
|:---------------:|:-------:|:------------------:|:-----------:|:---------------------------------------:|
| Role name| Text    | 200                | yes         | ROLE_USER                                |
| Is default | Boolean|               | yes         |     True                       |


ENTITY : Categories

| Attribute       | Type    | Length/Precision   | Required    | Example                                 |
|:---------------:|:-------:|:------------------:|:-----------:|:---------------------------------------:|
| Category name| Text    | 200                | yes         | Santé et Bien-être                               |







## MCD
![image](https://github.com/user-attachments/assets/4aaab0fb-8971-4d66-ae55-8c1a8de2f037)


## MLD
![image](https://github.com/user-attachments/assets/78094486-d53d-48a4-ad5d-a89e59104c44)


## MPD
```sql

CREATE TABLE t_categories(
	id INT GENERATED ALWAYS AS IDENTITY,
	category_name VARCHAR(200) NOT NULL,
	CONSTRAINT t_categories_pkey PRIMARY KEY(id),
	CONSTRAINT t_categories_unique UNIQUE (category_name)
);

CREATE TABLE t_users(
	id INT GENERATED ALWAYS AS IDENTITY,
	email VARCHAR(200) NOT NULL UNIQUE,
	nickname VARCHAR(200),
	password VARCHAR(255),
	CONSTRAINT t_users_pkey PRIMARY KEY(id),
	CONSTRAINT t_users_email_ukey UNIQUE (email)
);

CREATE TABLE t_activities(
	id INT GENERATED ALWAYS AS IDENTITY,
    activity_name VARCHAR(200) NOT NULL,
    description VARCHAR(2000),
    is_positive BOOLEAN NOT NULL,
    user_id INT,
    category_id INT,
    CONSTRAINT t_activities_pkey PRIMARY KEY(id),   
    CONSTRAINT t_activities_activity_name_user_id_ukey UNIQUE (activity_name, user_id),
    CONSTRAINT t_activities_users_fkey FOREIGN KEY (user_id) REFERENCES t_users(id),
    CONSTRAINT t_activities_categories_fkey FOREIGN KEY (category_id) REFERENCES t_categories (id)
);

CREATE TABLE t_tracking_logs(
	id INT GENERATED ALWAYS AS IDENTITY,
	tracked_day timestamp NOT NULL,
	is_pratice boolean NOT NULL,
	activity_id INT NOT NULL,
	CONSTRAINT t_tracking_logs_pkey PRIMARY KEY(id),
	CONSTRAINT t_tracking_logs_tracked_day_activity_id_ukey UNIQUE (tracked_day, activity_id),
	CONSTRAINT t_tracking_logs_activities_fkey FOREIGN KEY (activity_id) REFERENCES t_activities (id)
);

CREATE TABLE t_roles(
	id INT GENERATED ALWAYS AS IDENTITY,
	role_name varchar(200)NOT NULL UNIQUE,
	is_default boolean DEFAULT FALSE,
	CONSTRAINT t_role_pkey PRIMARY KEY (id),
	CONSTRAINT t_role_ukey UNIQUE (role_name)
	);

CREATE TABLE t_users_roles(
	id INT GENERATED ALWAYS AS IDENTITY,
	user_id INT NOT NULL,
	role_id INT NOT NULL,
	CONSTRAINT t_users_roles_pkey PRIMARY KEY(id),
	CONSTRAINT t_users_roles_ukey UNIQUE (user_id, role_id),
	CONSTRAINT t_users_roles_users_fkey FOREIGN KEY (user_id) REFERENCES t_users(id),
	CONSTRAINT t_users_roles_roles_fkey FOREIGN KEY (role_id) REFERENCES t_roles(id)
);
```

```
DROP TABLE IF EXISTS t_tracking_logs;
DROP TABLE IF EXISTS t_activities_categories;
DROP TABLE IF EXISTS t_activities;
DROP TABLE IF EXISTS t_users_roles;
DROP TABLE IF EXISTS t_users;
DROP TABLE IF EXISTS t_categories;
DROP TABLE IF EXISTS t_roles;

CREATE TABLE t_categories(
	id INT GENERATED ALWAYS AS IDENTITY,
	category_name VARCHAR(200) NOT NULL,
	CONSTRAINT t_categories_pkey PRIMARY KEY(id),
	CONSTRAINT t_categories_unique UNIQUE (category_name)
);

CREATE TABLE t_users(
	id INT GENERATED ALWAYS AS IDENTITY,
	email VARCHAR(200) NOT NULL UNIQUE,
	nickname VARCHAR(200),
	password VARCHAR(255),
	CONSTRAINT t_users_pkey PRIMARY KEY(id),
	CONSTRAINT t_users_email_ukey UNIQUE (email)
);

CREATE TABLE t_activities(
	id INT GENERATED ALWAYS AS IDENTITY,
    activity_name VARCHAR(200) NOT NULL,
    description VARCHAR(2000),
    is_positive BOOLEAN NOT NULL,
    user_id INT,
    category_id INT,
    CONSTRAINT t_activities_pkey PRIMARY KEY(id),   
    CONSTRAINT t_activities_activity_name_user_id_ukey UNIQUE (activity_name, user_id),
    CONSTRAINT t_activities_users_fkey FOREIGN KEY (user_id) REFERENCES t_users(id),
    CONSTRAINT t_activities_categories_fkey FOREIGN KEY (category_id) REFERENCES t_categories (id)
);

CREATE TABLE t_tracking_record(
	id INT GENERATED ALWAYS AS IDENTITY,
	tracked_date timestamp NOT NULL,
	done boolean NOT NULL,
	activity_id INT NOT NULL,
	CONSTRAINT t_tracking_record_pkey PRIMARY KEY(id),
	CONSTRAINT t_tracking_record_tracked_date_activity_id_ukey UNIQUE (tracked_date, activity_id),
	CONSTRAINT t_tracking_record_activities_fkey FOREIGN KEY (activity_id) REFERENCES t_activities (id)
);

CREATE TABLE t_roles(
	id INT GENERATED ALWAYS AS IDENTITY,
	role_name varchar(200)NOT NULL UNIQUE,
	is_default boolean DEFAULT FALSE,
	CONSTRAINT t_role_pkey PRIMARY KEY (id),
	CONSTRAINT t_role_ukey UNIQUE (role_name)
	);

CREATE TABLE t_users_roles(
	id INT GENERATED ALWAYS AS IDENTITY,
	user_id INT NOT NULL,
	role_id INT NOT NULL,
	CONSTRAINT t_users_roles_pkey PRIMARY KEY(id),
	CONSTRAINT t_users_roles_ukey UNIQUE (user_id, role_id),
	CONSTRAINT t_users_roles_users_fkey FOREIGN KEY (user_id) REFERENCES t_users(id),
	CONSTRAINT t_users_roles_roles_fkey FOREIGN KEY (role_id) REFERENCES t_roles(id)
);

--CREATE TABLE t_activities_categories(
--	activity_id INT NOT NULL,
--	category_id INT NOT NULL,
--	CONSTRAINT t_activities_categories_activities_fkey FOREIGN KEY (activity_id) REFERENCES t_activities (id),
--	CONSTRAINT t_activities_categories_categories_fkey FOREIGN KEY (category_id) REFERENCES t_categories (id),
--	CONSTRAINT t_activities_categories_ukey UNIQUE (activity_id, category_id)
--);
```

## DML script

## Diagramme de classe
