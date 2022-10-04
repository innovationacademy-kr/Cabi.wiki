
`DDL`이나 `Sample Data`의 변경사항이 발생하면 다음과 같은 프로세스를 따라야합니다.

````
# dev branch를 pull 받는다.
git pull origin dev

# 공유 노션에 있는 로컬 테스트용 샘플 데이터를 다시 받는다.(DDL이 변경되었으므로 해당 파일에도 변경사항이 생깁니다.) link: https://www.notion.so/hyunja/96e79cdde0554655a4e9ae97db19b259
cd [42cabi_v3 프로젝트 경로]/backend
mv ~/Downloads/*.sql ./database/credentials/

# docker 컨테이너를 제거한다. (--rmi all로 이미지까지 지우는게 젤 깔끔합니다.)
docker-compose down --rmi all

# docker 컨테이너를 재가동한다.
docker-compose up --build -d
````