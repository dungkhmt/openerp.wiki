# Backup and restore
* Pay attention to backup your database frequently

<!--- In order to to that you can use contab schedule task:
```
0 0,6 * * * /home/ubuntu/backupscript.sh
```
In this contab config, the script named _backupscript.sh_ will be run At minute 0 past hour 0 and 6.

If you want to check contab time config go [here](https://crontab.guru/#0_0,6_*_*_*)
--->

## Postgres 
Sử dụng 1 trong 2 cách sau để sao lưu và khôi phục TẤT CẢ cơ sở dữ liệu có trong một Postgres container:

### 1. Sao lưu và khôi phục thông thường

#### 1.1. Sao lưu
```docker exec -t <postgres-container-ID> pg_dumpall -c -U <db-user> > dump_`date +%d-%m-%Y"_"%H_%M_%S`.sql```

Trong đó:
* ```postgres-container-ID``` là ID của Postgres container, ID này lấy từ kết quả của lệnh ```docker ps```.
* ```db-user``` là tên người dùng trong Postgres, mặc định là <b>postgres</b>.
* ```dump_`date +%d-%m-%Y"_"%H_%M_%S` ``` là định dạng tên tệp sao lưu, lệnh sao lưu được chạy ở thư mục nào thì tệp này sẽ được tạo và lưu ở đó.

Ví dụ lệnh sao lưu:

```docker exec -t f631f7591397 pg_dumpall -c -U postgres > dump_`date +%d-%m-%Y"_"%H_%M_%S`.sql```

#### 1.2. Khôi phục
Tại thư mục chứa tệp sao lưu, chạy lệnh sau:

```cat <dump_file_name>.sql | docker exec -i <postgres-container-ID> psql -U <db-user>```

Trong đó:
* ```dump_file_name``` là tên tệp sao lưu muốn khôi phục.
* ```postgres-container-ID``` là ID của Postgres container, ID này lấy từ kết quả của lệnh ```docker ps```.
* ```db-user``` là tên người dùng trong Postgres, mặc định là <b>postgres</b>.

Ví dụ lệnh khôi phục:

```cat dump_10-08-2022_15_09_42.sql | docker exec -i bf5d29b3ec52 psql -U postgres```

### 2. Sao lưu và khôi phục kết hợp với nén
#### 2.1. Sao lưu
```docker exec -t <postgres-container-ID> pg_dumpall -c -U <db-user> | gzip -6 > dump_`date +%d-%m-%Y"_"%H_%M_%S`.gz```

Trong đó:
* ```postgres-container-ID``` là ID của Postgres container, ID này lấy từ kết quả của lệnh ```docker ps```.
* ```db-user``` là tên người dùng trong Postgres, mặc định là <b>postgres</b>.
* ```dump_`date +%d-%m-%Y"_"%H_%M_%S` ``` là định dạng tên tệp sao lưu, lệnh sao lưu được chạy ở thư mục nào thì tệp này sẽ được tạo và lưu ở đó.
* ```gzip``` là tên thuật toán nén được sử dụng.
* ```-6``` là mức nén, mức nén càng cao (tối đa là 11) thì hiệu quả nén càng cao nhưng thời gian nén càng lâu và ngược lại. Với lượng dữ liệu lớn, nên chọn mức nén từ 6 trở xuống.

Ví dụ lệnh sao lưu:

```docker exec -t bf5d29b3ec52 pg_dumpall -c -U postgres | gzip -9 > dump_`date +%d-%m-%Y"_"%H_%M_%S`.gz```

#### 2.2. Khôi phục
Tại thư mục chứa tệp sao lưu, chạy lệnh sau:

```gunzip < <dump_file_name>.gz | docker exec -i <postgres-container-ID> psql -U <db-user>```


Trong đó:
* ```dump_file_name``` là tên tệp sao lưu muốn khôi phục.
* ```postgres-container-ID``` là ID của Postgres container, ID này lấy từ kết quả của lệnh ```docker ps```.
* ```db-user``` là tên người dùng trong Postgres, mặc định là <b>postgres</b>.

Ví dụ lệnh khôi phục:

```gunzip < dump_10-08-2022_15_47_43.gz | docker exec -i 15c7150c66d3 psql -U postgres```

<!---
### backup
a Sample command:
```
docker exec -e PGPASSWORD=postgres-password -i container-name pg_dump -U postgres-user database-name > backup-dms.sql
```
by which:
* container-name is the postgre's container name.
* postgres-user is the postgres's user name
* database-name is the database name.
* backup-dms.sql is the backup file name.
### restore
a Sample command:
```
docker exec -e PGPASSWORD={put_password_here} -i baseweb_db_1 psql -U postgres -d dms  < backup-dms_200321.sql
```
by which:
* baseweb_db_1 is the postgre's container name.
* postgres is the postgres's user name
* dms is the database name.
* backup-dms_200321.sql is the backup file name.
Notice: Pay attention to the direction of Is less than and Is great than character.
--->

## MongoDB
### 1. Sao lưu
Phương pháp thực hiện là sao lưu dữ liệu ở bên trong container rồi sao chép dữ liệu sao lưu ra máy chủ. Chạy lần lượt các lệnh sau:

```docker exec -it <mongo-container-ID> sh```

```mongodump --out=<backup_folder_in_container>```

```docker cp <mongo-container-ID>:<backup_folder_in_container> <destination_folder_in_host>```

Trong đó:
* ```mongo-container-ID``` là ID của Mongo container, ID này lấy từ kết quả của lệnh ```docker ps```.
* ```backup_folder_in_container``` là đường dẫn tới thư mục muốn lưu các tệp dữ liệu sao lưu, thư mục này ở bên trong container, có thể tự chọn, không bắt buộc.
* ```destination_folder_in_host``` là đường dẫn tới thư mục muốn lưu các tệp dữ liệu sao lưu ở trên máy chủ.

Ví dụ lệnh sao lưu:

```docker exec -it 399d4c1184e8 sh```

```mongodump --out=/data/backup/dump_`date +%d-%m-%Y"_"%H_%M_%S` ```

```docker cp 399d4c1184e8:/data/backup/dump_10-08-2022_10_02_22 /root```

### 2. Khôi phục
Phương pháp thực hiện là sao chép dữ liệu sao lưu trên máy chủ vào trong container rồi khôi phục. Chạy lần lượt các lệnh sau:

```docker cp <destination_folder_in_host> <mongo-container-ID>:<backup_folder_in_container>```

```docker exec -it <mongo-container-ID> sh```

```mongorestore <backup_folder_in_container>```


Trong đó:
* ```mongo-container-ID``` là ID của Mongo container, ID này lấy từ kết quả của lệnh ```docker ps```.
* ```backup_folder_in_container``` là đường dẫn tới thư mục muốn lưu các tệp dữ liệu sao lưu, thư mục này ở bên trong container, có thể tự chọn, không bắt buộc.
* ```destination_folder_in_host``` là đường dẫn tới thư đang lưu các tệp dữ liệu sao lưu muốn khôi phục ở trên máy chủ.

Ví dụ lệnh khôi phục:

```docker cp /root/dump_10-08-2022_10_02_22 8c5675944965:/data/dump_10-08-2022_10_02_22```

```docker exec -it 8c5675944965 sh```

```mongorestore /data/dump_10-08-2022_10_02_22```

<!---
mongorestore dump-2013-10-25/

```
By which:
* dump-2013-10-25 is backup's folder 

_**Please check the 'deploy' branch, in which I put some sample configuration file.**_
--->
Documentation:
1. https://docs.mongodb.com/manual/tutorial/backup-and-restore-tools/#basic-mongodump-operations
2. https://www.postgresql.org/docs/9.1/backup.html--->