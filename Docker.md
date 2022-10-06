### Docker 명령어
- docker ps
     - option
          - a: Show all containers (default shows just running)
          - q: Only display container IDs

```bash
docker ps -qa  # 실행 중이 아닌 모든 컨테이너의 ID들을 출력
c777b1ff5aa0
4ecd52fa062f
```

- docker build
     - option
          - f: Name of the Dockerfile (Default is 'PATH/Dockerfile')
          - t: Name and optionally a tag in the 'name:tag' format

```bash
docker build -f { 현재 위치 } -t { 도커 허브 사용자 ID }/{ 도커 허브 사용자 Repository }:{ 태그 이름 }
docker build -f Dockerfile-nginx -t blahblah/repo:nginx # 현재 위치에 있는 Dockerfile-nginx 이름의 도커파일을 
                                                        # 태그를 붙여 빌드해서 이미지 생성
docker build -f ./docker/Dockerfile-app

├── docker
│   ├── Dockerfile-app
│   
├── Dockerfile-nginx

```