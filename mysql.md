sudo mysql --user=root --password

CREATE USER 'dev'@'localhost' IDENTIFIED BY '';
GRANT ALL PRIVILEGES ON dev.* TO 'dev'@'localhost' WITH GRANT OPTION;

CREATE USER 'dev_remote'@'%' IDENTIFIED BY '';
GRANT ALL PRIVILEGES ON dev.* TO 'dev_remote'@'%' WITH GRANT OPTION;