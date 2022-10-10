- Docker MySQL

```bash
docker run -it --name db001 -e MYSQL_ROOT_PASSWORD='root' -d percona:5.7.30
```

```bash
docker exec -it db001 bash
```

```bash
mysql -uroot -p
```