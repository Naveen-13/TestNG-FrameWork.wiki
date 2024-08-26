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

## Important methods in Selenium
    driver.getTitle()
    driver.getCurrentUrl()
    driver.close()
    driver.quit()
    driver.getpagesource() //To retrieve the current page's HTML source as a string.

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

driver.switchTo().alert().dismiss();

Need to switch the driver to alerts to perform various fuctions on it like accept, dissmiss, getText();

//h4[contains(text(),'Cucumber')]/ancestor::div[@class='product']//*[text()='ADD TO CART']

### WAITS/SYNCRONISATION in Selenium
**Implicit Wait** - Its is defined globally i.e for entire test case [performance issues get ignored in this]

    driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(4));

**Explicit Wait** - specific to particular locator

    WebDriverWait w = new WebDriverWait(driver, Duration.ofSeconds(5));
    w.until(ExpectedConditions.visibilityOfAllElementsLocatedBy(By.className(null)));

**Fluent Wait** -- it another explicit wait mechanism

fluent wait finds the web element repeatedly at regular interval of time

    Wait<WebDriver> fWait = new FluentWait<WebDriver>(driver).withTimeout(Duration.ofSeconds(30))
				.pollingEvery(Duration.ofSeconds(3));
		
		fWait.until(new Function<WebDriver, WebElement>(){
			public WebElement apply(WebDriver driver) {
				return driver.findElement(By.id(""));
			}
		});


### Action Class 
It is used to perform mouse and keyboard action (NOTE: build and perform is important in this)
we can also perform drag and drop using this

NOTE: keyboard events can also be send via sendkeys function e.g

    driver.findElements(By.xpath("//div[@id='gf-BIG']//td[1]//a")).get(i).sendKeys(Keys.CONTROL, Keys.ENTER); (no need of action class)

    driver.get("https://www.amazon.in/");

    Actions a = new Actions(driver);

    //to write in capital letters
    a.moveToElement(driver.findElement(By.id("twotabsearchtextbox"))).click().keyDown(Keys.SHIFT).sendKeys("hello").build().perform();
	 
    //use double click to select the entered text
    a.moveToElement(driver.findElement(By.id("twotabsearchtextbox"))).click().keyDown(Keys.SHIFT).sendKeys("hello").doubleClick().build().perform();

    a.moveToElement(driver.findElement(By.id("nav-link-accountList"))).build().perform();

    a.moveToElement(driver.findElement(By.id("nav-link-accountList"))).contextClick().build().perform();  [To perform right click]`

    Drag and Drop
		WebElement source = null;
		WebElement target = null;
		a.dragAndDrop(source, target);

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

    public class ClassName {
	public static void main(String[] args) {
		WebDriver driver = new ChromeDriver();
		driver.get("https://rahulshettyacademy.com/AutomationPractice/");
		System.out.println(driver.findElements(By.tagName("a")).size());
		int linkCount = driver.findElements(By.xpath("//div[@id='gf-BIG']//td[1]//a")).size();
		for (int i = 1; i < linkCount; i++) {
			//to open link in differnet tab
			driver.findElements(By.xpath("//div[@id='gf-BIG']//td[1]//a")).get(i).sendKeys(Keys.CONTROL, Keys.ENTER);
		}
		Set<String> windows = driver.getWindowHandles();
		Iterator<String> it = windows.iterator();
		String parentId = it.next();

		while (it.hasNext()) {
			driver.switchTo().window(it.next());
			System.out.println(driver.getTitle());
		}
		driver.switchTo().window(parentId); // this is to move to parent link
		driver.findElement(By.id("autocomplete")).sendKeys("hhhh"); // performing action on parent link just to validate

	}
    }

               
CALENDER PROBLEM ON HOLD -- TRY TO SOLVE IT ON spicejett website  -- section 11

### Scrolling handle via selenium:

We need to use the javascriptExecutor to perform scrolling

    public class ClassName {
	public static void main(String[] args) {
		WebDriver driver = new ChromeDriver();
		driver.get("https://rahulshettyacademy.com/AutomationPractice/");
		JavascriptExecutor js = (JavascriptExecutor) driver;

                //this is used to scroll the page
		js.executeScript("window.scrollBy(0, 500)");

                //document.querySelector('.tableFixHead').scrollTop=5000 is used to scroll the table present on webpage, .tableFixHead is css selector of  
                of table, scrollTop  means scroll the table down
		js.executeScript("document.querySelector('.tableFixHead').scrollTop=5000");

	}
    }


### Handling HTTPS certifications 

This can be done by using the ChromeOptions class and the reference name has to be passed as an argument to the ChromeDriver object

    public class ClassName {
	public static void main(String[] args) {
		ChromeOptions options = new ChromeOptions();
  
                //to accept the http cert
		options.setAcceptInsecureCerts(true);

		//Setting the proxy 
		Proxy proxy = new Proxy();
		proxy.setHttpProxy("ipaddress:3453");
		options.setCapability("proxy", proxy);
		
		//setting up the download directory
		Map<String, Object> prefs = new HashMap<String, Object>();
		prefs.put("download.default_directory", "/directory/path");
		options.setExperimentalOption("prefs", prefs);
		
		//to disable the location, microphone etc pop-ups
		options.setExperimentalOption("excludeSwitches",
			     Arrays.asList("disable-popup-blocking"));

		WebDriver driver = new ChromeDriver(options);
		driver.get("https://expired.badssl.com/");
		System.out.println(driver.getTitle());

	}
    }

**How to delete cookies from browser**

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

### EXCEl Data Driven Testing

Dependency Needed:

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

_Note: we used dataformatter cuz while retrieving the data from excel the datatype can be string, int etc but when we are catching the data in our method it need to be desired which we have mentioned in method arguments. So it will format it into desired one._