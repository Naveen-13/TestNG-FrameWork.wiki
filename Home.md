# Selenium basics

Maven-archetype-quickstart
**Selenium Features**:
* It is Open source
* It is exclusively for Web Based Applicarions
* Selenium Supports - Chrome, Firefox, IE, safari
* Supports multiple platform - Windows, Linux, Apple OS
* It can be coded in - java, C#, python, javascript, php, ruby

WebDriver driver = new ChromeDriver();

ChromeDriver() is a  constructor of ChromeDriver class which is implementing the WebDriver interface, driver is a local variable, new keyword is used to create the object.
WebDriver driver = new ChromeDriver();


Q: Difference between Selenium and Webdriver?
* Webdriver is a interface, ChromeDriver is class
* so when we write WebDriver driver = new ChromeDriver();
* it means ChromeDriver(); is implementing the Webdriver interface

Selenium Webdriver Architecture:
* After you trigger the Test, complete Selenium code (Client) which we have written will be converted to Json format
* Generated Json is sent to Browser Driver (Server) through http Protocol
* Note: Each browser contains a separate browser driver
* Browser drivers communicate with its respective browser and executes the commands by interpreting Json which It received on the browser.
* Browser Driver receives responses back from the browser and it sends Json response back to Client.


Note : crtl + shift + f is used to format the code in eclipse

## Selectors/Locators
* ID
* Xpath
* CSS Selector
* name
* Class Name
* Tag Name
* Link Text
* Partial Link Text

    < input type="text" placeholder="Username" id="inputUsername" 

    input --- tag name
    Red ----  Attribute
    Green --- Atrribute associated value

Rule of HTML
If the atrribute is "a" meaning anchor tag it means it is link.

    driver.findElements(By.xpath("//h4[@class='product-name']"));  ---- This Whole is called Web Element
    By.xpath("//h4[@class='product-name']"))   --- is locator

_NOTE: Absolute path start from the top of html and start with the single slash and relative XPath starts from middle of code and with double slash_

**Verify the custumized css/xpath in console**

For CSS --- $('csspath')

For xpath -- $x('//TagName[@attribute="value"]')    General note-- U can put single quote again in single qoute

**CSS Selector:**

* From class name --- tagname.ClassName      also if we have multiple class names then remove the spaces and add dot e.g  .class1.class2.class3
* From ID ----  tagname#ID
* Generic syntax ---  TagName[attribute='value']
* Index syntax -- TagName[attribute='value']:nth-child(indexValue)
* Parent to child -- ParentTagName  childTagName
* Regular Expression(Partial text) -- TagName[attribute*='value']

if any attribute value is too big then use
tagName[id*="------"];                   use star

**Xpath Selector:**
* Generic syntax -- //TagName[@attribute='value']
* Index syntax -- //TagName[@attribute='value'][indexValue]
* Parent to child -- //ParentTagName/childTagName
* Regular Expression(Partial text) -- //TagName[contains(@Attribute,'value')]
* Based on text -- //TagName[text()='textValue']         we can also put * in place of tagname means any tagname 
* Travelling from child to sibling -- //tagname/div[1]/following-sibling::tagname[1]
* Travelling from child to parent -- //taganame/div/button[1]/parent::tagnameofparent
* Flipkart xpath : //span[text()="40% off"]/ancestor::div[@class="_3pLy-c row"]//*[contains(text(),"REDMI")]

To check Xpath in console use=  $x("//*[contains(text(),'Contact Us')]")

[ancestor] means any higher parent and then if we want to move to any child from that we have to give // double slash also contains and text can be used together

We can also provide the one space and then // for the child xpath e.g //parentTag[@attribute,'value']  //childTag[---]


# Selenium Concepts:

### TestNG Assertion:
* Assert.assertFalse();
* Assert.assertEquals(actual, Excepted);
* Assert.assertEquals(actual text, "expected");

### Browser Navigation and Properties:
driver.manage().window().maximize();     --- to maximize to window
driver.navigate().to("URL");             --  to open another link while on selenium
driver.navigate().back();
driver.navigate().forward();


### DROPDOWNS:
Static Dropdown: 
if tagname is "Select" it means it's a static dropdown

Select dropdown = new Select(give the webelement/location of dropdown);
dropdown.select ---there are many methods by which we can select


### HANDLING JAVA ALERTS:
driver.switchTo().alert().accept();

Need to switch the driver to alerts to perform various fuctions on it like accept, dissmiss, getText();

//h4[contains(text(),'Cucumber')]/ancestor::div[@class='product']//*[text()='ADD TO CART']

### WAITS/SYNCRONISATION in Selenium
**Implicit Wait** - Its is defined globally i.e for entire test case [performance issues get ignored in this]

    driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(4));

**Explicit Wait** - specific to particular locator

    WebDriverWait w = new WebDriverWait(driver, Duration.ofSeconds(5));
    w.until(ExpectedConditions.visibilityOfAllElementsLocatedBy(By.className(null)));

**Fluent Wait** -- it anotjer explicit wait mechnism

fluent wait finds the web element repeadtely at regular interval of time


### Action Class 
It is used to perform mouse and keyboard action (NOTE: build and perform is important in this)
we can also perform drag and drop using this

NOTE: keyboard events can also be send via sendkeys function e.g

    driver.findElements(By.xpath("//div[@id='gf-BIG']//td[1]//a")).get(i).sendKeys(Keys.CONTROL, Keys.ENTER); (no need of action class)

    driver.get("https://www.amazon.in/");

    Actions a = new Actions(driver);

    a.moveToElement(driver.findElement(By.id("twotabsearchtextbox"))).click().keyDown(Keys.SHIFT).sendKeys("hello").build().perform();

    a.moveToElement(driver.findElement(By.id("nav-link-accountList"))).build().perform();

    a.moveToElement(driver.findElement(By.id("nav-link-accountList"))).contextClick().build().perform();  [To perform right click]`

### Window Handles:
    Set<String> windows = driver.getWindowHandles();
    Iterator<String> it = windows.iterator();
    String parentId = it.next();
    String childId = it.next();
    driver.switchTo().window(childId);
		
### Frames
HTML frames are used to divide your browser window into multiple sections where each section can load a separate HTML document.

    driver.switchTo().frame(driver.findElement(By.className("demo-frame")));

Tell me challenge faced by u and how u solved it?

                `driver.get("https://rahulshettyacademy.com/AutomationPractice/");`
		`System.out.println(driver.findElements(By.tagName("a")).size());`
		`int linkCount = driver.findElements(By.xpath("//div[@id='gf-BIG']//td[1]//a")).size();`
		`for(int i=1; i<linkCount; i++) {`
			`driver.findElements(By.xpath("//div[@id='gf-BIG']//td[1]//a")).get(i).sendKeys(Keys.CONTROL, Keys.ENTER);   //How to open multiple links in //differnt tabs`
		`}`
		`Set<String> windows = driver.getWindowHandles();`
		`Iterator<String> it = windows.iterator();`
		`String parentId = it.next();`
		
		`while(it.hasNext()) {`
			`driver.switchTo().window(it.next());`
			`System.out.println(driver.getTitle());`
		`}`
		`Thread.sleep(5000);`
		`driver.switchTo().window(parentId);  // this is did to again move to parent link`
		`driver.findElement(By.id("autocomplete")).sendKeys("hhhh");   //performing action on parent link just to validate  `
		
	`}`
CALENDER PROBLEM ON HOLD -- TRY TO SOLVE IT ON spicejett website  -- section 11

Scrolling handle via selenium:
We need to use the javascriptExecutor to perform scrolling
    public static void main(String[] args) {
		WebDriverManager.chromedriver().setup();
		WebDriver driver = new ChromeDriver();
		driver.get("https://rahulshettyacademy.com/AutomationPractice/");
		JavascriptExecutor js = (JavascriptExecutor)driver;
		js.executeScript("window.scrollBy(0, 500)");    //this is used to scroll browser
		js.executeScript("document.querySelector('.tableFixHead').scrollTop=5000");  //used to scroll particular table with CSS .tableFixHead
	}

}


Handling HTTPS certifications in Automated browsers
This can be done by using the ChromeOptions class and the reference name has to be passed as an argument to the ChromeDriver object

public class SSLCetificateHandle {

	public static void main(String[] args) {
		ChromeOptions options = new ChromeOptions();
		options.setAcceptInsecureCerts(true);
		WebDriverManager.chromedriver().setup();
		WebDriver driver = new ChromeDriver(options);
		driver.get("https://expired.badssl.com/");
		System.out.println(driver.getTitle());
	}
}

How to delete cookies from browser
driver.manage().deleteAllCookies();
driver.manage().deleteCookieName("fsufsfjk");

### Screenshot:

    TakesScreenshot ts = (TakesScreenshot) driver;
		File source = ts.getScreenshotAs(OutputType.FILE);
		File file = new File((System.getProperty("user.dir")) + "//reports//" + testCaseName + ".png");
		FileUtils.copyFile(source, file);

### Q: How to validate Broken link
    public class BLTest {
	    @Test
	    public void test1() throws MalformedURLException, IOException {
		SoftAssert check = new SoftAssert();
		WebDriver driver = new ChromeDriver();
		driver.get("https://rahulshettyacademy.com/AutomationPractice/");
		List<WebElement> urls = driver.findElements(By.xpath("//li[@class='gf-li']/a"));

		for (WebElement url : urls) {
			String link = url.getAttribute("href");
			HttpURLConnection connect = (HttpURLConnection) new URL(link).openConnection();
			connect.setRequestMethod("HEAD");
			connect.connect();
			int responeCode = connect.getResponseCode();
			check.assertTrue(responeCode<400, "The broken link is " + url.getText());
		}
		check.assertAll(); //This is important for softAssert

	}
}


## TestNG: is a testing framework
TestNG is a testing framework primarily used for Java applications. It stands for "Test Next Generation".
Also we don’t need main method of java to run our code. we can put all our code in one method and give the testng annotation to it
Syntax:
public class AppTest 
{
    @Test
    public void shouldAnswerWithTrue()
    {
        System.out.println("Method1");
    }
}

### Features of TestNG:
* Integration:
* Parameterization:
* Annotations-Based Testing:
* Flexible Test Configuration:
* Reporting:
* Parallel Execution:
* Dependency Management:

### Annotations in TestNG:

@FindBy annotations are used to locate web elements by different locators (such as id, xpath, cssSelector, etc.).

    @FindBy(css=".action__submit")
    WebElement submitbuttonElement;

    BeforeTest - will execute before the test set
    AfterTest

    BeforeSuite - will execute before the test suite
    AfterSuite

    BeforeMethod - will execute before every test method present in that class
    AfterMethod

    BeforeClass - will execute will before that class
    AfterClass

### TestNG XML file

How to create TestNG xml file
Right click the project > select TestNG > convert to TestNG

Suite > test > class
Note: we can create one more test set in test block but withtin the suite which will contain other class

**TESTNG FILE DETAILS**

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite parallel="tests" name="Suite">

<test thread-count="5" name="Submit Order validation">
<classes>
<class name="FrameWork.tests.StandAloneTest"/>
</classes>
</test> <!-- Test -->

<test thread-count="5" name="Error Validation on Login page">
<classes>
<class name="FrameWork.tests.ErrorValidation"/>
</classes> 
</test>

</suite> <!-- Suite -->

* <test> XML tag is used to create the test module which then contains the classes, packages to define. The thread-count="5" means that how many parallel threads will be used to execute the tests within that specific <test> tag or context.

* <class> xml tag is used to give the class name which we want to run

To run the tests in parallel give parallel="tests" attribute on suites line we can methods 

**Excluding and including particular method from a class file**

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">

<suite name="Test NG Demo">

  <test thread-count="5" name="Test">
    <classes>
    
      <class name="demo.TestNG.TestNgDemo2"/>
      <class name="demo.TestNG.TestNgDemo1">
      <methods>
      <include name="demoOne"/>
      </methods>
      </class>
      <class name="demo.TestNG.Day1">
        <methods>
          <exclude name="Flatloan"/>
          <include name="Mobile.*"/>        //Regular expression
        </methods>
      </class>
      
    </classes>
  </test> 

</suite> 

**Running all testcases using pacakage level**

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="pacakage testcases">

  <test name="Running all pacakage testcases">
    <packages>
    <package name="demo.TestNG"/>
    </packages>
  </test> 
</suite> 


**Grouping in TestNG **

    @Test(groups = {"Error Handling"})
    public void loginError() {
    [landingPage.loginApplication("naveen@gfffmail.com](mailto:landingPage.loginApplication()", "Naveen@9797");
    Assert.assertEquals("Incorrect email or password.", landingPage.errormessageText());
    }

**XML Syntax for the groups**

    <suite name="Suite">
    <groups>
    <run>
    <include name="Error Handling"></include>
    </run>
    </groups>
    <test thread-count="5" name="Test">
    <classes>
    <class name="FrameWork.tests.ErrorValidation"/>
    </classes>
    </test> <!-- Test -->
    </suite> <!-- Suite -->

Note: After adding the groups tag to method and providing it on the XML file the test does not run as the before and after method does not contains groups and they won't run and if we want to run particular method always without adding it on any group then we need to mention

    @AfterMethod(alwaysRun = true)
    public void tearDown() {
    driver.quit();
   }

**Annotation Helper Attribute**

* If we want one method to execute before the other one the we can use dependsOnMethods
> @Test(dependsOnMethods= {"MethodName","Method2"})

* if we want to skip particular test method then we can use enabled=false
> @Test(enabled=false)

* if we want to wait particular method to excute before it throws the error
> @Test(timeOut=4000)


Global Properties:
We can define the some global properties in one file and get the data from it and use it in our test class
For this the file extension should be ".properties". Now to use the file we use the Properties class

Properties prop = new Properties();
FileInputStream fis = new FileInputStream(
System.getProperty("user.dir") + "[\\src\\main\\java\\FrameWork\\resources\\GlobalData.properties](file://src/main/java/FrameWork/resources/GlobalData.properties)");
prop.load(fis);
String browserName = prop.getProperty("browser");

Details about the System.getProperty()
In Java, System.getProperty() is a method used to retrieve system properties. It allows you to access system-related information such as operating system details, environment variables, and Java Virtual Machine (JVM) configuration.
 
When you call System.getProperty("propertyName"), you provide the name of the property you want to access. For example:
String javaVersion = System.getProperty("java.version");
String osName = System.getProperty("os.name");
 
The getProperty() method returns a String value associated with the specified property name. Some common properties include:
 
"java.version": Retrieves the version of the Java runtime.
"os.name": Fetches the name of the operating system.
"user.home": Provides the user's home directory.
"user.dir": Retrieves the current working directory.
These properties can vary depending on the system and environment where the Java program is running. The method is helpful when you need to access specific system-related information within your Java application.


Driving the data from the json file using the Data Providers:

Step 1: Create the json file (fileName.json)
	
	[
	    {
	        "email" : "naveen@gmail.com",
	        "password" : "Naveen@9797",
	        "product" : "ZARA COAT 3"
	    },
	    {
	        "email" : "naveen@gmail.com",
	        "password" : "Naveen@9797",
	        "product" : "IPHONE 13 PRO"
	    },
	]
	
	
Step 2:Reading the Json data.First we need to convert json into String then to HashMap

public List<HashMap<String, String>> getJsonData() throws IOException {
        //Reading the file to String 
        File file = new File(System.getProperty("user.dir") + "[\\src\\test\\java\\FrameWork\\data\\data.json](file://src/test/java/FrameWork/data/data.json)");
        String jsonContent = FileUtils.readFileToString(file, StandardCharsets.UTF_8);
        
        //String to HashMap using Jackson Datbind dependency
        ObjectMapper mapper = new ObjectMapper();
        List<HashMap<String, String>> data = mapper.readValue(jsonContent, new TypeReference<List<HashMap<String, String>>>() {
        });
        return data;
    }

Step 3: Create the dataProvider in which we catch the List of HashMap

    @DataProvider
    public Object[][] getData() throws IOException{
        List<HashMap<String, String>> data = getJsonData();
        return new Object[] [] {
            { data.get(0)}, {data.get(1)} }
        };
    }


Note: The Object is a return type and is generic we can also use String here, [][] is a 2 dimensional Array

Step 4: catching the DataProvider in our Test

@Test(dataProvider = "getData")
    public void alone(HashMap<String, String> input) throws InterruptedException, IOException {

String countryName = "India";        
ProductCatalogue productcatalogue = landingPage.loginApplication(input.get("email"),input.get("password"));
productcatalogue.getProductList();
MyCart mycart = productcatalogue.addProductToCart(input.get("product"));



Impelmenting the ExtentReport in TestNG Framework and adding Screenshot when Test fails
Step 1: (First add the ExtendReport) Dependency.
Creating the ExtendSparkReported class object which is used to config our report. 

    public void config() {

        String path  = System.getProperty("user.dir") + "//reports//index.html";  
        ExtentSparkReporter reporter =  new ExtentSparkReporter(path);
        reporter.config().setReportName("Web Automation");
        reporter.config().setDocumentTitle("Test Report");

		ExtentReports report = new ExtentReports();
        report.attachReporter(reporter);
        report.setSystemInfo("Tester", " Naveen Bhat");
    }

Note: we have to initiate this report object in evert Test case in TestNg to make it simpler we will use the ITestListners (report.create("TestcaseName))

Step 2:
Now we have to attach ExtendTest test = report.create("TestCaseName") to every test for that we will use ITestListners
Create a class and implement ITestListener and then add unImplemented menthods.

ExtentReports report = ExtentReporterTestNg.config();
    ExtentTest test;
    ThreadLocal<ExtentTest> extentTest = new ThreadLocal<ExtentTest>();
    @Override
    public void onTestStart(ITestResult result) {
        test = report.createTest(result.getMethod().getMethodName());
        extentTest.set(test);
    }
    @Override
    public void onTestSuccess(ITestResult result) {
        test.log(Status.PASS, "Test Passed");
    }
    @Override
    public void onTestFailure(ITestResult result) {
        extentTest.get().fail(result.getThrowable());
        String path = null;
        try {
            driver = (WebDriver) result.getTestClass().getRealClass().getField("driver").get(result.getInstance());
        } catch (Exception e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        } 
        try {
            path = takeScreenshot(result.getMethod().getMethodName(), driver);
        } catch (IOException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
        extentTest.get().addScreenCaptureFromPath(path , result.getMethod().getMethodName());
    }
    @Override
    public void onTestSkipped(ITestResult result) {

    }
    @Override
    public void onTestFailedButWithinSuccessPercentage(ITestResult result) {
    }
    @Override
    public void onTestFailedWithTimeout(ITestResult result) {
    
    }
    @Override
    public void onStart(ITestContext context) {

    }
    @Override
    public void onFinish(ITestContext context) {
        report.flush();
    }




Step 3: We need to provide the ITestListners to our Pom.xml File
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPEsuiteSYSTEM "https://testng.org/testng-1.0.dtd">
<suiteparallel="tests"name="Suite">
<listeners>
<listener class-name="FrameWork.baseComponents.TestNGListners"/>
</listeners>
<testthread-count="5"name="Submit Order validation">
<classes>
<classname="FrameWork.tests.StandAloneTest"/>
</classes>
</test><!-- Test -->
<testthread-count="5"name="Error Validation on Login page">
<classes>
<classname="FrameWork.tests.ErrorValidation"/>
</classes>
</test>
</suite><!-- Suite -->


Implementing Threadlocal to avoid sync issues:
ThreadLocal<ExtentTest> extentTest = new ThreadLocal<ExtentTest>();

Iretry Analizer to re-run the failed Testcases


Test Execution via Maven:
First install maven in the machine

Now need to add the Maven Surefire plugin in pom.xml file

<plugin>
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-surefire-plugin</artifactId>
<version>3.2.5</version>
<configuration>
<suiteXmlFiles>
<suiteXmlFile>testsSuite/testng.xml</suiteXmlFile>
</suiteXmlFiles>
</configuration>
</plugin>

To run the xml file via maven we need to create different profiles for each of our testng.xml file. Add the below code after the  </dependencies>

<profiles>
<profile>
<id>EndToEnd</id>
<build>
<pluginManagement>
<plugins>
<plugin>
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-surefire-plugin</artifactId>
<version>3.2.5</version>
<configuration>
<suiteXmlFiles>
<suiteXmlFile>testsSuite/testng.xml</suiteXmlFile>
</suiteXmlFiles>
</configuration>
</plugin>
</plugins>
</pluginManagement>
</build>
</profile>
<profile>
<id>ErrorValidation</id>
<build>
<pluginManagement>
<plugins>
<plugin>
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-surefire-plugin</artifactId>
<version>3.2.5</version>
<configuration>
<suiteXmlFiles>
<suiteXmlFile>testsSuite/errorvalidation.xml</suiteXmlFile>
</suiteXmlFiles>
</configuration>
</plugin>
</plugins>
</pluginManagement>
</build>
</profile>
</profiles>
Maven command to run the profile testng xml file
mvn test -P <id>               ex. mvn test -P ErrorValidation

Passing the parameter from maven command
mvn test -P ErrorValidation -D browser=chrome








}




Parameterizing from TestNG File
we can define it in at test level or suite level

<test name="Test set 1">
  <parameter name="URL" value="www.goggle.com"/>
<parameter name="URL1" value="www.goggle.com/map"/>
    <classes>

to access the parameter in the method 
@Parameters({"URL"})
@Test
public void Flatloan(String url){
	System.out.println("Flat loan");
	System.out.println(url);
	
DATA PROVIDER
@DataProvider
public Object[][] dataSet(){
	Object[][] data = new Object[3][2];
	data[0][0] = "username1";
	data[0][1] = "password1";
	
	data[1][0] = "username2";
	data[1][1] = "password2";
	
	data[2][0] = "username3";
	data[2][1] = "password3";
	
	return data;
}

To use this set of data in the method use
@Test(dataProvider = "dataSet")
	public void MobileAndroid(String username, String password){
		System.out.println("Mobile Android");
		System.out.println(username + " " + password);
	}




Q: How will you achieve data parametrization
using the parameterizng in testng file or data providers

ITestListener : Its a Interface that comes with couple of methods predefined
Usage: if we want to capture the screenshot when ever our test fails then we will put the screenshot code in the listner class file and under the failure block

Syntax:
public class ListnersDemo implements ITestListener{

	@Override
	public void onTestStart(ITestResult result) {
		
	}

	@Override
	public void onTestSuccess(ITestResult result) {
		System.out.println("Test case is passed so i exceuted" + result.getName);  //to get the name of test method
	}

	@Override
	public void onTestFailure(ITestResult result) {
		
	}

	@Override
	public void onTestSkipped(ITestResult result) {
		
	}

}

TO use this class via testng xml file we have to deine the listners at suite level

<suite name="lenovo project">
<listeners>
<listener class-name="demo.TestNG.ListnersDemo"/>
</listeners>


Q : How to run the tests in parrallel in TestNG
<suite name="lenovo project" parallel="tests" thread-count="2">

Q: How to open the TestNg Report?
Right click on the test-output folder > right click on index.html > properties> copy the path and open in browser

NOTE: when doing the inheritance(extends) if we define the @BeforeTest in the parent class file then if we run the child class only it will also run the @BeforeTest methods without calling it

EXCEl Data Driven Testing
Q: How to drive the data from excel to testcases
Ans: By using the Apache POI API
Dependency Needed:
git
<dependency>
<groupId>org.apache.poi</groupId>
<artifactId>poi-ooxml</artifactId>
<version>5.2.4</version>
</dependency>
<!-- https://mvnrepository.com/artifact/org.apache.poi/poi -->
<dependency>
<groupId>org.apache.poi</groupId>
<artifactId>poi</artifactId>
<version>5.2.5</version>
</dependency>
We will use data providers with the excel cuz it will run the testcase for each data set and give the report for each data set

public class User {
	DataFormatter formatter = new DataFormatter();
	@Test(dataProvider="datadriven")
	public void method1(String name, String email, String gender, String depatment) {
		System.out.println(name+email+gender+depatment);
	}
	
	@DataProvider(name="datadriven")
	public Object[][] method() throws IOException {
		FileInputStream file = new FileInputStream("N:\\Book1.xlsx");
		XSSFWorkbook wb = new XSSFWorkbook(file);
		XSSFSheet sheet = wb.getSheetAt(0);
		int rowCount = sheet.getPhysicalNumberOfRows();
		//getting the column count
		XSSFRow row = sheet.getRow(0);
		int cellCount = row.getLastCellNum();
		//Storing the data in multi-dimentional array
		Object data[][] = new Object[rowCount-1][cellCount];
		for(int i=0; i<rowCount-1; i++) {
			row = sheet.getRow(i+1);
			for(int j=0; j<cellCount; j++) {
				XSSFCell cell = row.getCell(j);
				data[i][j] = formatter.formatCellValue(cell);
			}
		}
		return data;
	}
}
Note: we used dataformatter cuz while retreving the data from excel the datatype can be string, int etc but when we are catching the data in our method it need to be desired which we have mentioned in mehod arguments. So it will format it into desired one``