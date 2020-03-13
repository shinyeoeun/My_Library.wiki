# Intro
스크립트 수행 테스트 결과를 레포트형식으로 공유하기 위해 검색하던 중, <br/>
테스트결과를 HTML파일로 출력해주는 Extent Reports라는 프레임워크를 발견하여 적용해 보았다 <br/>

※ 현재 2,3,4 버전까지 출시됬는데 4써보다 스크린샷 첨부기능 구현에서 실패해서 2를 적용함 ㅠ  

## Demo
![2020-03-13_17h46_47](https://user-images.githubusercontent.com/25470405/76604770-ae0c8080-6552-11ea-922c-be73d8892299.gif)

# Usage 
## 1. extent report 라이브러리 적용

maven 쓰므로 pom파일에 의존성 정의

```xml
pom.xml

        <dependency>
            <groupId>com.relevantcodes</groupId>
            <artifactId>extentreports</artifactId>
            <version>2.41.2</version>
        </dependency>
```

## 2. 레포트 설정 파일 작성

레포트의 타이틀, 테마, 날짜표기형식 등을 정의 

```xml
report_config.xml

<?xml version="1.0" encoding="UTF-8"?>
<extentreports>
    <configuration>
        <encoding>UTF-8</encoding>
        <protocol>https</protocol>
        <theme>dark</theme>
        <documentTitle>LINE Test Automation Result Report</documentTitle>
        <reportName> LINE Test Automation Report</reportName>
        <reportHeadline> 10.3.0 (BETA) </reportHeadline>
        <dateFormat>yyyy-MM-dd</dateFormat>
        <timeFormat>HH:mm:ss</timeFormat>

        <scripts>
            <![CDATA[
      $(document).ready(function() {
      });
      ]]>
        </scripts>

        <scripts>
            <![CDATA[
       $(document).ready(function() {
             $('.dashboard-view').click();
       });
	]]>
        </scripts>

        <styles>
            <![CDATA[

      ]]>
        </styles>
    </configuration>
</extentreports>
```

## 3. 스크린샷 기능 구현
* Step1. 프로젝트에 스크린샷을 저장할 폴더 생성(여기서는 screenshot라는 이름으로 작성)
* Step2. 스크린샷을 찍고 저장한 경로를 반환하는 메소드 작성
```java
android_utils.class

    static public String getScreenshot(WebDriver driver) throws IOException {
        TakesScreenshot ts = (TakesScreenshot) driver;
        File src = ts.getScreenshotAs(OutputType.FILE); 
        String dest = System.getProperty("user.dir")+"/Screenshot/"+System.currentTimeMillis()+".png"; // 스크린샷폴더 지정
        File target = new File(dest);
        FileUtils.copyFile(src, target);

        return dest;
    }
```
이제 아래 코드로 스크린샷을 리포트에 첨부할수 있음!
```java
test.log(LogStatus.INFO, test.addScreenCapture(android_utils.getScreenshot(driver)));
```
※ 스크린샷이 엑박으로 표시될 경우에는 경로문제일 가능성이 있음<br/>
   레포트파일을 프로젝트 외부에서 열면 해결됨

## 4. 스크립트 작성
아래 템플릿 복사해서 편집할것! <br/>
활용법은 공식홈페이지 참조

```java
import com.relevantcodes.extentreports.ExtentReports;
import com.relevantcodes.extentreports.ExtentTest;
import com.relevantcodes.extentreports.LogStatus;

public class extnetReportsTemplete {

    static ExtentTest test;
    static ExtentReports report;

    @BeforeClass
    @Parameters({"platform", "port", "udid", "device", "ver", "autoname", "systemp"})
    public void setUp(String platformName, String port, String udid, String deviceName, String platformVersion, String automationName, String systemPort) throws MalformedURLException {
        // Todo Capability 설정
        report = new ExtentReports(System.getProperty("user.dir") + "\\LINE_TestAutomation_Report_Send_"+android_utils.getNowDateTime()+".html"); // 리포트 작성 경로 지정
        report.loadConfig(new File("report_config.xml")); // 리포트 설정파일 로드
    }

    @Test
    public void TC_01_##### () throws Exception {
        test = report.startTest("Case: ##### ");
        test.log(LogStatus.INFO, "Step: ##### ");
        test.log(LogStatus.INFO, "Expected Result: ##### ");
        // Todo 테스트 스탭 수행
        test.log(LogStatus.INFO, "Test Result: ##### )";
        // Todo 결과판정
    }

    // 테스트결과별로 출력내용을 정의. 여기서는 Fail시 Exception내용과 스크린샷을 리포트에 표시하도록 설정
    @AfterMethod
    public void getResult(ITestResult result) throws Exception {
        if (result.getStatus() == ITestResult.FAILURE){
            test.log(LogStatus.FAIL, result.getName());
            test.log(LogStatus.FAIL, result.getThrowable());
            test.log(LogStatus.FAIL, "Test Case Fail" + test.addScreenCapture(android_utils.getScreenshot(driver)));
        } else if (result.getStatus() == result.SUCCESS){
            test.log(LogStatus.PASS, result.getName());
        }
        report.endTest(test);
        report.flush();
    }

    @AfterClass
    public void endTest() {
        driver.quit();
    }
}
```

이렇게 구성하고 스크립트를 실행하면 테스트 종료후 지정한 폴더에 결과레포트가 HTML형식으로 출력됨
이후 젠킨스 post-build Action > publish HTML reports > index page에 위 파일경로를 입력하면 결과리포트 베포환경 구축완료!  

![2020-03-13_18h07_14](https://user-images.githubusercontent.com/25470405/76606391-82d76080-6555-11ea-97cf-a900f4b14d1f.png)

끝!

## 참조
* extentreports 공식
> https://extentreports.com/
* report-config.xml 템플릿
> https://github.com/rifath25/Team_02_WebAutomationFramework/blob/master/CNN/Extent-Report/report-config.xml
