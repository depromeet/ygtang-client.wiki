## ⚡️사용 방법
mkcert를 brew로 설치합니다
brew install mkcert
mkcert -install

루트 폴더로 가서
mkcert localhost  
<img width="372" alt="image" src="https://user-images.githubusercontent.com/69200669/166092044-29ec2e36-bf64-49c8-9327-d651368cec09.png">  
그러면 루트 폴더에 pem 파일 생길 겁니다

yarn httpsdev 명령어 엔터
그럼 https://localhost:3000 에 개발환경이 https로 적용됩니다.

관련PR: https://github.com/depromeet/11th_7team_web/pull/89