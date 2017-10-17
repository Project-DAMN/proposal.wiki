SENSORS
-------
- type :: string
- name :: string
- location :: tuple

READINGS (TimeScale table)
--------
| field          | type           |
| :------------- | :------------- |
| sensor_id      | foreign key    |
| timestamp      | primary key    |
| reading        | ?? non null    |