## Dictionnaire des données
## MCD

![Capture d'écran 2025-01-03 004422](https://github.com/user-attachments/assets/cf51cbc3-e652-4336-a5b7-400b3be52422)



## MLD

![Capture d'écran 2025-01-03 004411](https://github.com/user-attachments/assets/71ffe53f-b927-4203-9561-5dc4cc463885)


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