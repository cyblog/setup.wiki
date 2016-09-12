CREATE DATABASE connvxku_wp614;


GRANT ALL ON connvxku_wp614.* TO connvxku_wp614@localhost IDENTIFIED BY '123';


mysqldump --opt -u connvxku_wp614 -p connvxku_wp614 > whizzleconnvxku_wp614.sql


mysql -u connvxku_wp614 -p connvxku_wp614 < connvxku_wp614-17-07.sql


wget limit rate : --limit-rate=800K
