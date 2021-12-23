## 키 저장 및 서버에 접근하기

```jsx
chmod 400 ~/keys/swlabs-cadet.pem
ssh -i ~/keys/swlabs-cadet.pem ec2-user@3.38.166.176
```

<br>

## Nginx 설치

```jsx
sudo amazon-linux-extras install nginx1.12
sudo systemctl start nginx
```

<br>

[참고 - okdevtv.com/mib/nginx](https://okdevtv.com/mib/nginx)

<aside>
💡 sudo yum update

</aside>

<br>

## Nginx 설치 확인

```jsx
curl localhost
```

<img src="https://reflective-red-24f.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F58095792-7ea9-4213-9683-3d09e7609719%2F%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-12-22_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_1.52.34.png?table=block&id=f32bea73-6017-4179-9507-a452b85f46c3&spaceId=7973048c-6587-48ae-b8cc-353e1605fa0e&width=2000&userId=&cache=v2">

<br>

## Node 설치하기

```jsx
mkdir local
cd local
```

node 설치

```jsx
//node 설치
wget https://nodejs.org/dist/v16.13.1/node-v16.13.1-linux-x64.tar.xz
//압축 풀기
tar xvf node-v16.13.1-linux-x64.tar.xz
//확인
ls -altr
cd node-v16.13.1-linux-x64/bin
```

[Node.js](https://nodejs.org/en/)

짝수 버전 - 안정적인 배포

홀수 버전 - 테스트용

<br>

## PATH 추가

```jsx
vi ~/.bash_profile
source ~/.bash_profile
```

![스크린샷 2021-12-22 오후 2.13.20.png](https://reflective-red-24f.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F9babe5c9-a169-4e03-a8d6-0c788b1eba0e%2F%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-12-22_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.13.20.png?table=block&id=9eb28f29-c1e0-414d-aecd-a6715d22a27d&spaceId=7973048c-6587-48ae-b8cc-353e1605fa0e&width=2000&userId=&cache=v2)

```jsx
sudo amazon-linux-extras list
```

<br>

## Vite 설치

```jsx
npm init vite 42cabi -- --template react-ts

cd 42cabi
npm i
npm run dev - 개발용
npm run build - 빌드용
npx vite --host - 실행
```

<br>

## Reverse Proxy

```jsx
vi /etc/nginx/nginx.conf
```

![스크린샷 2021-12-22 오후 2.44.30.png](https://reflective-red-24f.notion.site/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F2a3ec22c-9342-4a60-bd57-adf1a88e4d63%2F%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2021-12-22_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.44.30.png?table=block&id=bc94a45a-f348-42f8-89ea-5fc753be7da5&spaceId=7973048c-6587-48ae-b8cc-353e1605fa0e&width=2000&userId=&cache=v2)

위와 같이 수정!

```jsx
sudo nginx -t
sudo systemctl restart nginx
```