# Intro
공통유틸의 메소드가 많아지면서 API문서가 필요해져 javadoc를 작성해 보았다

## Usage

### 1. 클래스에 javadoc형식으로 코멘트 작성
```java
    /**
     * 디바이스 화면을 캡쳐하여 png로 저장
     * @param driver 안드로이드 드라이버
     * @return 스크린샷 저장 경로
     * @exception IOException 입출력 에러
     */
    static public String getScreenshot(WebDriver driver) throws IOException {
        TakesScreenshot ts = (TakesScreenshot) driver;
        File src = ts.getScreenshotAs(OutputType.FILE);
        String dest = System.getProperty("user.dir")+"/Screenshot/"+System.currentTimeMillis()+".png";
        File target = new File(dest);
        FileUtils.copyFile(src, target);

        return dest;
    }
```
### 2. javadoc 출력
Tool > Generate JavaDoc 

* 설정내용
   + Locale: `ko_KR`
   + Other command line arguments: 
     `-encoding UTF-8 -charset UTF-8 -docencoding UTF-8`
 
     ![2020-03-12_12h36_20](https://user-images.githubusercontent.com/25470405/76599899-3d149b00-6549-11ea-9d2d-e1b95164c159.png)

### 3. 결과물 확인

![2020-03-13_16h48_54](https://user-images.githubusercontent.com/25470405/76600658-aea11900-654a-11ea-8451-dcd2df485f47.gif)

[javadoc.zip](https://github.com/shinyeoeun/Parallel_TestAutomation_Line_App/files/4328409/javadoc.zip)

## 참조
* Intellij 에서 javadoc 문서 만들기<br/>
> https://shinheechul.tistory.com/43