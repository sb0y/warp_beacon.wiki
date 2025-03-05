## Installing `mongodump` and `mongorestore` without MongoDB service
```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
apt update
apt install mongodb-org-tools
```

## Backing up the whole database
```bash
mongodump --username=root --password='changeme'
mv dump mongo_dump_1
```

## Restoring the database from a backup
```bash
mongorestore /root/mongo_dump_1 --username=root --password='changeme'
```