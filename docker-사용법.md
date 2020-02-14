cd ~/jjwow73/MeerChat (대충 MeerChat 폴더로 이동하라는 의미)  
sudo docker build -t meerserver .  
sudo docker run -it -p 8080:8080 --rm --name meerserver meerserver  
  
sudo docker images => 존재하는 이미지 확인  
sudo docker ps -al => 실행 중인 도커 프로세스 전부 확인  
sudo docker rmi 이미지 해쉬 번호 or 이미지 이름 => 이미지 삭제  