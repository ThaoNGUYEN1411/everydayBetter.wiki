## Dictionnaire des données
## MCD
![image](https://github.com/user-attachments/assets/8c4d6f04-4062-467a-adf2-67f5a0ca89ca)



## MLD

![image](https://github.com/user-attachments/assets/af82c7aa-9fd1-4f0c-88d1-e87fa7804ce8)


## MPD
```
CREATE TABLE t_habits(
	id_habit INT GENERATED ALWAYS AS IDENTITY,
	habit_name VARCHAR(200)NOT NULL,
	description VARCHAR(2000),
	is_positive boolean NOT NULL,	
	reset_counter VARCHAR NOT NULL,
	label_name VARCHAR(200),
	CONSTRAINT t_habits_pkey PRIMARY KEY(id_habit),
	CONSTRAINT t_habit_ukey UNIQUE (habit_name)
);
```