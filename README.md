# Step 1: Install MariaDB server
sudo apt-get update && sudo apt-get install -y mariadb-server

# Step 2: Start and check MariaDB service status
sudo service mariadb start
sudo service mariadb status

# Step 3: Create database and user with privileges
sudo mysql -e "CREATE DATABASE lab; CREATE USER 'main'@'localhost' IDENTIFIED BY 'lab-password'; CREATE USER 'main'@'127.0.0.1' IDENTIFIED BY 'lab-password'; GRANT ALL PRIVILEGES ON lab.* TO 'main'@'localhost'; GRANT ALL PRIVILEGES ON lab.* TO 'main'@'127.0.0.1'; FLUSH PRIVILEGES;"

# Step 4: Create contacts table and run CRUD operations
mysql -h 127.0.0.1 -P 3306 -u main -plab-password lab -e "CREATE TABLE contacts (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50), phone VARCHAR(20), email VARCHAR(50)); INSERT INTO contacts (name, phone, email) VALUES ('Asha', '9876543210', 'asha@example.com'); INSERT INTO contacts (name, phone, email) VALUES ('Ravi', '9123456780', 'ravi@example.com'); SELECT * FROM contacts; UPDATE contacts SET phone = '9000000001' WHERE name = 'Ravi'; DELETE FROM contacts WHERE name = 'Asha'; SELECT * FROM contacts;"

# Step 5: Test access control with wrong password
mysql -h 127.0.0.1 -u main -pwrong-password lab

# Step 6: Backup, drop table, restore, and verify data
mysqldump -h 127.0.0.1 -u main -plab-password lab > lab-backup.sql
mysql -h 127.0.0.1 -u main -plab-password lab -e "DROP TABLE contacts;"
mysql -h 127.0.0.1 -u main -plab-password lab < lab-backup.sql
mysql -h 127.0.0.1 -u main -plab-password lab -e "SELECT * FROM contacts;"
```[cite: 1]
