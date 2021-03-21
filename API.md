### Introduction
SDT RESTful API is made using Flask. Data internaly store in SQLite database. Database consists of one table `devices` with 9 columns
1. `id` - unique id assigned to each record by SQLite database. If record is deleted from database, its id won't be assigned again.
2. `host` - server hostname.
3. `device` - storage device mount point.
4. `state` - disk state determined from its usage in percents. Three states should be used: alert, warning and normal.
5. `size_mb` - disk size in mebibytes. This number should be integer.
6. `free_mb` - disk free space in mebibytes. This number should be integer.
7. `used_perc` - disk used space in percents. This number should be integer.
8. `ip` - clients IP address. IP is determined by Flask module itself.
9. `updated` - last date-time record was updated. Date-time is determined by Flask module itself.

Only `id` type in database is integer, other columns type is varchar.

### API GET

work in progress..