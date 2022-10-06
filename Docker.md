### Docker 명령어
#### 대부분의 명령어는 --help 옵션으로 검색
- docker ps
     - option
          - -a 
               - Show all containers (default shows just running)
               - **모든 컨테이너 목록을 보여줌(실행 중 아닌것도 포함)**
          - -q 
               - Only display container IDs
               - **컨테이너의 ID만 출력**

```bash
docker ps -qa  # 실행 중이 아닌 모든 컨테이너의 ID들을 출력
c777b1ff5aa0
4ecd52fa062f
```

- docker build
     - option
          - -f
               - Name of the Dockerfile (Default is 'PATH/Dockerfile')
               - **빌드 할 Dockerfile 경로**
          - -t: 
               - Name and optionally a tag in the 'name:tag' format
               - **빌드 된 이미지 이름:태그 설정**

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

- docker push NAME[:TAG]
```bash
docker push { DockerHub User }/{ Repository }:{ Tag }
docker push blahblah/repo:latest # 로컬에 docker image ls 했을때 이미지 이름 형식이 같으면 해당 DockerHub에 푸쉬 
```

- docker pull { DockerHub User }/{ Repository }:{ Tag }
```bash
docker pull ubuntu:latest # Ubuntu 최신 버전의 이미지를 받음
docker pull blahblah/repo:latest # DockerHub blahblah 사용자의 repo 저장소에서 latest 태그를 가진 이미지를 받음
``` 

- docker run 
     - option
          - -d
               - Run container in background and print container ID
               - **컨테이너를 백그라운드로 실행**
          - -e
               - Set environment variables
               - **환경 변수 설정**
          - -i
               - Keep STDIN open even if not attached
               - **표준입력 유지**
          - -p
               - Publish a container`s port(s) to the host
               - **포트 연결**
          - -t
               - Allocate a pseudo-TTY
               - **TTY 할당**
          - -v
               - Bind mount a volume
               - **마운트 옵션(설정 파일, 저장된 데이터 등등)**
          - --name
               - Assign a name to container
               - **컨테이너에 이름 부여**
          - --rm
               - Automatically remove the container when it exits
               - **컨테이너를 나가면 자동으로 삭제 해줌**