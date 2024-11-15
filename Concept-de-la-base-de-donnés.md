## Dictionnaire des données
## MCD
![image](https://github.com/user-attachments/assets/397e96f8-42bf-4c51-ab13-81794c58f987)
![image](https://github.com/user-attachments/assets/0ca13fa6-0091-4dc9-8b33-d78c76897cd2)


## MLD
![image](https://github.com/user-attachments/assets/dd6dbd88-bf18-4d03-b991-61962897c369)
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