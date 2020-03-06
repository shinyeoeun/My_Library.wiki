# Intro
이슈보고나 BTS등록시 첨부할 로그/스크린샷/동영상을 커맨드 몇줄로 PC에 바로바로 저장해주는 처리를 구현해보았다<br/>

* 동작영상
> 로그 > 스크린샷 > 동영상 순으로 취득

![2020-03-06_11h54_51](https://user-images.githubusercontent.com/25470405/76045802-77a69280-5fa1-11ea-9d67-85391ef15025.gif)

# Usage

## 사전작업: 취득한 파일들을 저장할 폴더작성해두자!
> 본 예제에서는 아래와같이 스크린샷/동영상/로그를 저장할 폴더를 각각 따로 작성함

![2020-03-06_09h49_52](https://user-images.githubusercontent.com/25470405/76039477-eed32b00-5f8f-11ea-9b8f-95d360a8fd79.png)

## 1. 로그를 따보자

### adb logcat {태그명：중요도} > {파일을 저장할 PC경로}

> 중요도 옵션(뒤로갈수록 중요도↑): verbose < debug < info < warning < error < fatal < silent <br/>
본 예제에서는 중요도 error(E)인 로그만 필터링 해봄

```sh
# 로그 중 에러태그(E)가 붙은 행만 필터링해서 지정한 경로에 텍스트파일로 출력
adb logcat -d *:E > C:\ADB_TEST\log\log.txt
```
* 결과
![2020-03-06_11h41_38](https://user-images.githubusercontent.com/25470405/76045067-75dbcf80-5f9f-11ea-8323-d62862c65bb6.png)


## 2. 스크린샷을 따보자
스크린샷은 shell이 아닌 exec-out로 직접 리다이레트하므로 sdcard경유할 필요없이 단 하나의 커맨드로 해결가능함!
### adb exec-out screencap -p > {파일을 저장할 PC경로}
```sh
adb exec-out screencap -p > C:\ADB_TEST\screenshot\screenshot.png
```
* 결과
![2020-03-06_11h20_36](https://user-images.githubusercontent.com/25470405/76044060-8b9bc580-5f9c-11ea-99c8-210cdc11386f.png)

## 3. 동영상을 따보자
동영상의 경우 shell로 sdcard에 저장한 다음 다시 그 파일을 PC로 추출하는 작업이 필요하기 때문에 아래의 3스탭이 필요함
> 제약사항<br/>
>- 최대 녹화시간은 3분으로 제한됨<br/>
>- 동영상의 저장형식은 mp4만 가능함<br/>
>- 오디오는 녹화되지 않음 
>※ ffmpeg(영상스트림 encode/decode 오픈소스)를 쓰면 gif같은 다른형식으로 변환할수 있다고 함
 
### ① 녹화파일을 디바이스의 sdcard에 보관
> --size/--bit-rate등의 옵션을 붙여 해상도비율/비트전송률을 지정할수도 잇음
### adb shell screenrecord {sdcard경로+파일명}
```sh 
adb shell screenrecord /sdcard/screen_record_temp.mp4
```

### ② 녹화가 끝났으면 ctrl + C로 중지

### ③ sdcard로부터 녹화한 파일을 PC로 추출
### adb pull {sdcard경로+파일명} {파일을 저장할 PC경로}
```sh 
adb pull /sdcard/screen_record_temp.mp4 C:\ADB_TEST\video
```
* 결과
![2020-03-06_11h18_34](https://user-images.githubusercontent.com/25470405/76044073-935b6a00-5f9c-11ea-8898-38ffef48fecc.png)
***

# 보족 

* 로그를 초기화하고 싶을때
### adb logcat -c

* sdcard에 저장된 파일을 삭제하고싶을때
> sdcard에 임시저장한 파일을 삭제하려면 아래의 rm(remove) 커맨드 입력
### adb shell rm {sdcard경로+파일명}
```sh 
adb shell rm /sdcard/screen_record_temp.mp4
```

***


## 참고자료
* screencapに対する考察 - adbでスクリーンキャプチャを取る方法
> https://qiita.com/frameair/items/0c8113c716f87ccb8a37
* 모바일 앱 테스팅에 유용한 Android ADB활용법
> https://m.blog.naver.com/wisestone2007/221291465414