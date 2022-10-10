- Docker MySQL

```bash
docker run -it --name db001 -e MYSQL_ROOT_PASSWORD=${ password } -d percona:5.7.30 # e: 환경 변수, d: 데몬으로(백그라운드)
docker exec -it db001 bash # bash로 db001 컨테이너 실행
```