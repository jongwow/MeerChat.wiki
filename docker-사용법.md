cd ~/jjwow73/MeerChat (대충 MeerChat 폴더로 이동하라는 의미)  
sudo docker build -t meerserver .  (도커파일을 토대로 도커 컨테이너 이미지 생성)  
sudo docker run -it -p 8080:8080 --rm --name meerserver meerserver <br/>   
-it : 컨테이너 안에서 터미널을 사용하기 위한 옵션  
-p : 호스트의 8080포트로 들어오는 패킷을 도커 컨테이너의 8080포트로 포워딩하라는 옵션  
--rm : 프로세스가 종료되면 컨테이너를 종료하라는 옵션  
  
sudo docker images => 존재하는 이미지 확인  
sudo docker ps -al => 실행 중인 도커 프로세스 전부 확인  
sudo docker rmi 이미지 해쉬 번호 or 이미지 이름 => 이미지 삭제
  
도커의 작동 원리는 다른 블로그 글을 보는 것을 추천!  
https://tech.osci.kr/docker/2018/09/10/45749387/