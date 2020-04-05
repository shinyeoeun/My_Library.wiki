# Requirement

- Xcode 인스톨 
> 앱스토어

- Homebrew 인스톨
```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

- node.js 인스톨
```sh
$ brew install node
```

- appium 관련모듈 인스톨
```sh
$ npm install -g appium # appium 
$ npm install -g wd # appium client
$ npm install -g appium-doctor # appium doctor
```

- appium doctor로 환경구성 체크
```sh
$ appium-doctor 
# 콘솔결과 확인후 필요에 따라 아래 커맨드로 필요모듈 설치
$ brew install libimobiledevice --HEAD
$ brew install carthage
$ npm install -g ios-deploy
$ sudo gem install xcpretty
```

### 추가: 맥북에서 안드로이드 테스트하려면
환경변수에 JAVA_HOME, ANDROID_HOME을 정의해야함
순서는 java/android 각각의 설치경로 확인 > bash_profile에 해당경로 추가

### 디폴트 설치경로 

|Name|PATH|
|--------|--------|
|JAVA|/Library/Java/JavaVirtualMachines/|
|ANDROID |/Users/$USER/Library/Android/sdk/|


### bash_profile 입력내용
```sh
# java
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_121.jdk/Contents/Home
export PATH=$PATH:$JAVA_HOME/bin

# android
export ANDROID_HOME=/Users/$USER/Library/Android/sdk/
export PATH=$PATH:$ANDROID_HOME
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/platform-tools
```