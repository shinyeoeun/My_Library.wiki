
### adb shell dumpsys meminfo
> 메모리 사용 정보
```sh
# Chrome앱의 메모리정보 취득
adb shell dumpsys meminfo com.android.chrome
```
### adb shell dumpsys cpuinfo
> CPU 프로세서 사용 정보
```sh
# Chrome앱의 CPU정보 취득
adb shell dumpsys cpuinfo com.android.chrome
```
※ 같은 동작을 하는 adb shell top 커맨드도 있음

### adb shell dumpsys activity
> 액티비티에 대한 정보
```sh
# 현재 활성화 된 액티비티들 출력(크롬,라인 앱 활성화 상태)
adb shell dumpsys activity activities | findstr -i run
```
![2020-03-05_14h46_26](https://user-images.githubusercontent.com/25470405/75952785-1627ea80-5ef3-11ea-9796-31ba9966a2bc.png)

### adb shell dumpsys window
> 키보드와 윈도우에 대한 정보
```sh
# 현재 윈도우에 표시되고 있는 앱의 정보를 출력 (크롬 실행중인 상태)
adb shell dumpsys window windows | findstr "mFocusedApp"
```
![2020-03-05_14h46_54](https://user-images.githubusercontent.com/25470405/75952863-4e2f2d80-5ef3-11ea-8b4a-081bc75cb82a.png)

### adb shell am force-stop {패키지}
> 패키지 강제종료
```sh
# clomo mdm(보안프로그램) 강제 종료
adb shell am force-stop com.clomo.android.mdm
```

### adb kill-server / adb start-server
> adb 서버 종료 / 시작

### adb shell pm list packages {필터할 패키지명}
> 디바이스에 설치된 패키지 리스트 출력
```sh
# 이름에 music이 포함된 패키지리스트 출력
adb shell pm list package music
```
### adb shell getprop ro.build.version.release
> 안드로이드 버전 확인

### adb logcat 
> 로그 취득
```sh
# 로그 초기화
adb logcat -c
# 로그 중 에러태그(E)가 붙은 행만 필터링해서 지정한 경로에 텍스트파일로 출력
adb logcat -d *:E > C:\ADB_TEST\log.txt
```

### 옵션
## -s
> 여러 개의 장치를 연결했을 때 특정한 디바이스를 지정할 때 사용
```sh
# 디바이스 R58M46AFQGD만 콕 집어 ip 취득 
adb -s R58M46AFQGD shell ifconfig
```

## findstr
> 특정 문자열을 포함한 열을 추출하여 출력해줌
```sh
# chrome앱 메모리정보 중 TOTAL만 추출 
adb shell dumpsys meminfo com.android.chrome | findstr TOTAL
```
※ mac과 같은 linux환경에서는 grep커맨드를 써야함

***

## 참고자료
QA 끝! ADB 설치부터 사용까지
> http://labs.brandi.co.kr/2018/08/10/kimcy.html