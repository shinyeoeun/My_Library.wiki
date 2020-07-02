Selenium Grid란?Selenium Grid는 다른 브라우저에서 다른 컴퓨터에서 테스트를 실행할 수있는 테스트 도구입니다. Selenium Suite의 일부로 서로 다른 브라우저, 운영 체제 및 시스템에서 여러 테스트를 실행하는 것을 전문으로합니다. 원하는 브라우저, 브라우저 버전 및 원하는 운영 체제를 지정하여 Selenium Remote로 연결할 수 있습니다. 이 값은 Selenium Remote의 기능을 통해 지정합니다.Selenium Grid에는 허브와 노드라는 두 가지 주요 요소가 있습니다.Selenium Grid는 여러 컴퓨터에서 병렬로 테스트를 쉽게 실행할 수있는 스마트 프록시 서버입니다. 하나의 서버가 허브 역할을하는 원격 웹 브라우저 인스턴스로 명령을 라우팅하면됩니다. 이 허브는 JSON 형식의 테스트 명령을 등록 된 여러 그리드 노드로 라우팅합니다.Hub는 여러 컴퓨터에서 테스트를 동시에 실행하여 각기 다른 테스트를 수행하는 대신 중앙에서 다른 브라우저를 관리합니다. Selenium Grid를 사용하면 여러 시스템과 브라우저에서 단일 테스트를 모두 수행 할 수 있으므로 브라우저 간 테스트를 쉽게 수행 할 수 있으므로 결과를 쉽게 분석하고 비교할 수 있습니다.여러 디바이스를 병렬로 동시에 테스트하려면 Selenium Grid를 이용하여 분산환경을 구성해주어야 함.>여러 디바이스를 병렬로 동시에 테스트하려면 Selenium Grid를 이용하여 분산환경을 구성해주어야 함.1. Selenium Standalone Server 구축
	* selenium-server-standalone.jar 파일 다운로드 (※ 여기서는 3.7.1 버전 사용)
	* 다운로드 경로 이동 및 아래 커맨드로 서버실행

java -jar selenium-server-standalone-3.141.59.jar -role hub -port 4444
	* 브라우저에서 URL확인

http://localhost:4444/grid/console#
	* Grid Console창이 표시되면 서버구축 OK

2.각 디바이스별로 Configuration json파일 생성※ 디바이스별 포트는 각각 다르게 설정(Port:4721～) 
	* 디바이스 A (갤럭시 S10)

{  "capabilities":      [        {         "deviceName": "Galaxy",          "version":"8.0",          "maxInstances": 2,          "platform":"Android",          "udid": "RF8M512ASVM"        }      ],  "configuration":  {    "cleanUpCycle":2000,    "timeout":30000,    "proxy": "org.openqa.grid.selenium.proxy.DefaultRemoteProxy",    "url":"http://127.0.0.1:4725/wd/hub",    "host": "127.0.0.1",    "port": 4725,    "maxSession": 1,    "register": true,    "registerCycle": 5000,    "hub": "http://127.0.0.1:4444/grid/register/",    "hubPort": 4444,    "hubHost": "127.0.0.1"  }}
	* 디바이스 B (Pixel 3)

{  "capabilities":      [        {         "deviceName": "pixel",          "version":"10.0",          "maxInstances": 2,          "platform":"Android",          "udid": "8BSX1EF7A"        }      ],  "configuration":  {    "cleanUpCycle":2000,    "timeout":30000,    "proxy": "org.openqa.grid.selenium.proxy.DefaultRemoteProxy",    "url":"http://127.0.0.1:4729/wd/hub",    "host": "127.0.0.1",    "port": 4729,    "maxSession": 1,    "register": true,    "registerCycle": 5000,    "hub": "http://127.0.0.1:4444/grid/register/",    "hubPort": 4444,    "hubHost": "127.0.0.1"  }}3.Appium서버 실행(=그리드서버 연동)
	* Appium Desktop기동 > Advanced탭에서 아래내용 수정-Server Port > json파일에 정의한 포트번호-Allow Session Override > 체크-Node Config File Path > 위에서 작성한 json파일 경로


	* Appium Server기동 > Appium 콘솔에 아래 로그 출력되면 Appium서버실행 OK

[Appium] Appium successfully registered with the grid on http://127.0.0.1:4444
	* 디바이스 수만큼 위 작업 반복
	* 그리드서버(http://localhost:4444/grid/console#)에서 노드 추가여부 확인

4.분산환경 구성 확인최종적으로 아래와 같이 표시되면 분산환경구성 OK 5.테스트 스크립트 작성
	* 클래스에 각 TC스크립트 작성(예시)

@Testpublic void TC_01_launchApp() throws InterruptedException {    logger = reports.createTest("LINE앱 실행");    logger.log(Status.INFO, "Now 패키지: " + driver.getCurrentPackage() + "// Now 엑티비티: " + driver.currentActivity());    try {        Assert.assertEquals(driver.currentActivity(), ".activity.main.MainActivity");    } catch (Exception e) {        logger.log(Status.FAIL, "LINE앱 실행 실패");    }    logger.log(Status.PASS, "LINE앱 실행 성공");    Thread.sleep(1000);}@Testpublic void TC_02_accessLineOutTap() throws InterruptedException {    logger = reports.createTest("Home탭 화면 표시확인");    long startTime = System.currentTimeMillis();    // calltab button click    element = driver.findElementByXPath("(//android.view.ViewGroup[@content-desc=\"@{bottomNavigationBarButtonViewModel.contentDescription\"])[4]/android.view.View");    element.click();    // 탭 헤더 텍스트 취득    try {        String headerTitle = driver.findElementById("jp.naver.line.android:id/header_title").getText();        Assert.assertEquals(headerTitle, "通話");    } catch (Exception e) {        logger.log(Status.FAIL, "[통화] 탭 표시 실패");    }    logger.log(Status.PASS, "[통화] 탭 표시 성공");    long endTime = System.currentTimeMillis();    logger.log(Status.INFO, "TC소요시간: " + TimeUnit.MILLISECONDS.toSeconds(endTime - startTime));}@Testpublic void TC_03_call() throws InterruptedException {    // keypad button click    System.out.println("LineOut 송신");}@Testpublic void TC_04_callReceive() throws InterruptedException {    System.out.println("일반 전화 수신");}@Testpublic void TC_05_verifyCall() throws InterruptedException {    System.out.println("LineOut송신여부 확인");}
	* TestNG Suite xml에 각각의 디바이스 정보 및 수행 method(TC)를 정의※기본적으로 TestNG는 XML 파일에서 찾은 순서대로 테스트를 실행클래스와 메소드를 순서대로 실행하지 않으려면 preserve-order 속성을 false로 설정

<?xml version="1.0" encoding="UTF-8"?><!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" ><suite name="Suite" parallel="tests" thread-count="2" verbose="5">    <test name="LineOutCall" preserve-order="false">        <parameter name="platform" value="Android"/>        <parameter name="appl" value="thisisapp"/>        <parameter name="port" value="4725"/>        <parameter name="udid" value="RF8M512ASVM"/>        <parameter name="device" value="Galaxy S10"/>        <parameter name="ver" value="8.0"/>        <parameter name="autoname" value="UiAutomator2"/>        <parameter name="systemp" value="8200"/>        <classes>            <class name="LineOutTest">                <methods>                    <include name="TC_01_launchApp"/>                    <include name="TC_02_accessLineOutTap" />                    <include name="TC_03_call" />                    <include name="TC_05_verifyCall"/>                    <exclude name="TC_04_callReceive"/>                </methods>            </class>        </classes>    </test> <!-- LineOut Call Test -->    <test name="LineOutReceive" preserve-order="false">        <parameter name="platform" value="Android"/>        <parameter name="appl" value="thisisapp"/>        <parameter name="port" value="4729"/>        <parameter name="udid" value="8BSX1EF7A"/>        <parameter name="device" value="pixel 3"/>        <parameter name="ver" value="10.0"/>        <parameter name="autoname" value="UiAutomator2"/>        <parameter name="systemp" value="8200"/>        <classes>            <class name="LineOutTest">                <methods>                    <include name="TC_04_callReceive"/>                    <exclude name="TC_01_launchApp"/>                    <exclude name="TC_02_accessLineOutTap"/>                    <exclude name="TC_03_call"/>                    <exclude name="TC_05_verifyCall"/>                </methods>            </class>        </classes>    </test> <!-- LineOut Receive Test --></suite> <!-- Suite -->
	* Run configurlation을 아래와같이 설정 후 스크립트 실행 


	* 스크립트가 2개의 디바이스에서 병렬로 수행되면 OK

・참고자료: https://dejavuqa.tistory.com/129https://automationcalling.com/2018/09/03/installing-appium-desktop-and-setting-up-selenium-grid/




* Distributed Parallel Execution of Appium Tests with Selenium Grid<br/>
> https://medium.com/onefootball-locker-room/distributed-parallel-execution-of-appium-tests-with-selenium-grid-4c29b8600baf