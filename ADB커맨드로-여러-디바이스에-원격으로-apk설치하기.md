# 디바이스 원격 조작
USB 뽑고 꽂고 너무 귀찮을때 유용!

* adb tcpip {포트번호}
> 디바이스가 TCP/IP연결을 수신가능하도록 포트를 염
* adb shell ifconfig | findstr inet
> 디바이스의 ip주소 취득 (디바이스 설정메뉴에서도 확인가능)
* adb connect {ip주소}
> 디바이스 접속

USB케이블 제거 후 adb devices의 디바이스명이 ip:port형식으로 표시되면 원격조작 가능!

![2020-03-05_16h14_46](https://user-images.githubusercontent.com/25470405/75957061-8f780b00-5efc-11ea-940b-348f3eb1d524.png)

# 여러 테스트 디바이스에 동시에 빌드(.apk)를 설치해보자
