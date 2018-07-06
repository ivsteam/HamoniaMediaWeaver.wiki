## Contents
* [사용방법](https://github.com/ivsteam/HamoniaMediaWeaver/wiki/How-to-use#사용방법)
* [프로그램 실행방법](https://github.com/ivsteam/HamoniaMediaWeaver/wiki/How-to-use#프로그램-실행방법)
* [WebRTC Stream Resolution](https://github.com/ivsteam/HamoniaMediaWeaver/wiki/How-to-use#webrtc-stream-resolution)
* [버그 제출 및 기타 이슈 제안](https://github.com/ivsteam/HamoniaMediaWeaver/wiki/How-to-use#버그-제출-및-기타-이슈-제안)
* [참여하기](https://github.com/ivsteam/HamoniaMediaWeaver/wiki/How-to-use#참여하기)
* [릴리즈 관리](https://github.com/ivsteam/HamoniaMediaWeaver/wiki/How-to-use#릴리즈-관리)
* [개발에 참여하신 분](https://github.com/ivsteam/HamoniaMediaWeaver/wiki/How-to-use#개발에-참여하신-분)


***
## _사용방법_
1) 먼저 [https://hamonia.kr](https://hamonia.kr) 사이트로 접속해서 방을 생성합니다.
2) 개설자는 방 주소를 대화하고 싶은 다른 참여자와 공유하세요.
3) 참여자는 방 개설자에게 전달받은 주소를 웹브라우저로 붙여넣기 합니다.

## _프로그램 실행방법_
```bash
 - git clone https://github.com/ivsteam/HamoniaMediaWeaver.git
 - cd HamoniaMediaWeaver-master
 - sudo npm install 
 - sudo node server.js
 - https://localhost
```
## _WebRTC Stream Resolution_
```bash
Video Stream Resolution Setting
 		mandatory: {
			maxWidth: 1920,
			maxHeight: 1080,
			minWidth: 1280,
			minHeight: 720,
			minAspectRatio: 1.77,
			minFrameRate: 30,
			maxFrameRate: 64
		 }
  
Audio Stream Resolution Setting  
 		mandatory: {
 		echoCancellation: true,
 		googEchoCancellation: true,
 		googAutoGainControl: true,
 		googAutoGainControl2: true,
 		googNoiseSuppression: true,
 		googHighpassFilter: true,
 		googTypingNoiseDetection: false,
 		}
```

## _버그 제출 및 기타 이슈 제안_

이 프로젝트와 관련하여 이슈는 [상단의 이슈 탭](https://github.com/ivsteam/HamoniaMediaWeaver/issues)을 이용해 주세요.

## _참여하기_

참여자 지침 [CONTRIBUTING.md](https://gist.github.com/PurpleBooth/b24679402957c63ec426) 을 먼저 읽어보시고, 참여는 [상단의 Pull requests 탭](https://github.com/ivsteam/HamoniaMediaWeaver/pulls)을 따라 제출해주세요.
## _릴리즈 관리_

[릴리즈 목록](https://github.com/ivsteam/HamoniaMediaWeaver/tags) 에서 확인 가능합니다.

## _개발에 참여하신 분_

이 프로젝트에 참여한 개발자들을 보시려면 [contributors](https://github.com/ivsteam/HamoniaMediaWeaver/contributors) 에서 확인하세요.