## Add To Cart Problem

    public class Demo {

	public static void main(String[] args) throws InterruptedException {
		WebDriver driver = new ChromeDriver();
		driver.manage().window().maximize();
		WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(5));
		driver.get("https://rahulshettyacademy.com/seleniumPractise/#/");
		String[] veggies = { "Cashews", "Beetroot", "Pista", "Walnuts" };
		addToCart(driver, veggies);
		driver.findElement(By.cssSelector(".cart-icon")).click();
		driver.findElement(By.xpath("//button[contains(text(),'PROCEED TO CHECKOUT')]")).click();
		wait.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//input[@class='promoCode']")));
		driver.findElement(By.xpath("//input[@class='promoCode']")).sendKeys("rahulshettyacademy");
		driver.findElement(By.xpath("//button[contains(text(),'Apply')]")).click();
		wait.until(ExpectedConditions.visibilityOfElementLocated(By.cssSelector(".promoInfo")));
		driver.findElement(By.xpath("//button[contains(text(),'Place Order')]")).click();
		Select select = new Select(driver.findElement(By.xpath("//select")));
		select.selectByVisibleText("India");
		driver.findElement(By.xpath("//*[@type='checkbox']")).click();
		driver.findElement(By.xpath("//*[contains(text(),'Proceed')]")).click();

	}

	public static void addToCart(WebDriver driver, String[] veggies) throws InterruptedException {
		int j = 0;
		List<String> veggie = Arrays.asList(veggies);
		Thread.sleep(3000);
		List<WebElement> products = driver.findElements(By.xpath("//h4[@class='product-name']"));
		for (int i = 0; i <= products.size() - 1; i++) {
			String[] productName = products.get(i).getText().split("-");
			String product = productName[0].trim();

			if (veggie.contains(product)) {
				j++;
				driver.findElements(By.xpath("//div[@class='product-action']/button")).get(i).click();
				if (j == veggies.length) {
					break;
				}
			}

		}
	}

    }

## Open links in diff. tab
There were around 30 links in our link which we needed to validate wether they are working on each test. so we used to click the link and come back to main link and then so on due to this the execution time was about around 10 mins as we have to wait each time when we click the link and return back to main link. So to overcome this we introduced the iterator concept and opened all the links in single shot on different tabs and by using the iterator concept we grabbed the each tittle and reduced the our test time to less then a minute.

    public class Demo {

	public static void main(String[] args) throws InterruptedException {
		WebDriver driver = new ChromeDriver();
		driver.manage().window().maximize();
		driver.get("https://rahulshettyacademy.com/AutomationPractice/");
		List<WebElement> links = driver.findElements(By.xpath("(//tr/td/ul)[1]//a"));

		for (int i = 1; i < links.size(); i++) {
			links.get(i).sendKeys(Keys.CONTROL, Keys.ENTER);
		}

		Set<String> window = driver.getWindowHandles();
		Iterator<String> it = window.iterator();
		while (it.hasNext()) {
			driver.switchTo().window(it.next());
			System.out.println(driver.getTitle());
		}

	 }

    }


## Calendar Problem
	public static void main(String[] args) throws InterruptedException {
		WebDriver driver = new ChromeDriver();
		driver.manage().window().maximize();
		driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(5));
		String month = "6";
		String date = "15";
		String year = "2027";
		String[] expected = { month, date, year };
		driver.get("https://rahulshettyacademy.com/seleniumPractise/#/offers");
		driver.findElement(By.cssSelector(".react-date-picker__calendar-button")).click();
		driver.findElement(By.cssSelector(".react-calendar__navigation__label")).click();
		driver.findElement(By.cssSelector(".react-calendar__navigation__label")).click();
		driver.findElement(By.xpath("//button[text()='" + year + "']")).click();
		driver.findElements(By.cssSelector(".react-calendar__year-view__months__month"))
				.get(Integer.parseInt(month) - 1).click();
		driver.findElement(By.xpath("//abbr[text()='" + date + "']")).click();
		List<WebElement> cal = driver.findElements(By.cssSelector(".react-date-picker__inputGroup__input"));
		for (int i = 0; i < cal.size(); i++) {
			Assert.assertEquals(cal.get(i).getAttribute("value"), expected[i]);
		}

	}

## Java Streams
* Filter
* ForEach
* Sorting
* Limit
* Map
* Count
* Merging
* distinct

	public static void main(String[] args) throws InterruptedException {
		List<String> arr1 = Arrays.asList("Naveen","Vishal","Tom","Jerry","Rahul");
		List<String> arr2 = Arrays.asList("Hector", "Thomas", "Valkarie", "Linda");
		//Print name which starts with req letter
		arr1.stream().filter(a->a.startsWith("N")).forEach(a->System.out.println(a));
		
		//print name which has length less than 4
		arr1.stream().filter(a->a.length()<4).forEach(a->System.out.println(a));
		
		//print names which has length less than 4 in uppercase
		arr1.stream().filter(a->a.length()<4).map(a->a.toUpperCase()).forEach(a->System.out.println(a));
		
		//perform sorting
		arr1.stream().filter(a->a.length()>4).sorted().map(a->a.toUpperCase()).forEach(a->System.out.println(a));
		
		//limiting the result
		arr1.stream().filter(a->a.length()>4).sorted().map(a->a.toUpperCase()).limit(1).forEach(a->System.out.println(a));
		
		//Merging Two list
		Stream<String> newStream = Stream.concat(arr1.stream(), arr2.stream());
		
		//match it returns boolean
		Boolean flag = newStream.anyMatch(a->a.equalsIgnoreCase("naveen"));
		Assert.assertTrue(flag);
		
		//collect is used to convert stream into set, list, map
		List<String> list = arr1.stream().filter(a->a.length()>4).sorted().map(a->a.toUpperCase())
		.collect(Collectors.toList());
		
		//(Distinct) print the unique nums and with sorted
		List<Integer> nums = Arrays.asList(1,3,3,3,2,2,2,4,5,5,5);
		nums.stream().distinct().sorted().forEach(n->System.out.println(n));
		
 	}

## Pagination
	public void test() {
		WebDriver driver = new ChromeDriver();
		driver.manage().window().maximize();
		driver.get("https://rahulshettyacademy.com/seleniumPractise/#/offers");
		driver.findElement(By.xpath("//span[text()='Veg/fruit name']")).click();
		List<WebElement> veggies = driver.findElements(By.xpath("//tr/td[1]"));
		List<String> orginalList = veggies.stream().map(s -> s.getText()).collect(Collectors.toList());
		List<String> sortedList = orginalList.stream().sorted().collect(Collectors.toList());
		Assert.assertTrue(orginalList.equals(sortedList));
		List<String> price;
		do {
			List<WebElement> row = driver.findElements(By.xpath("//tr/td[1]"));
			price = row.stream().filter(s -> s.getText().equalsIgnoreCase("Wheat")).map(s -> getprice(s))
					.collect(Collectors.toList());
			price.forEach(s -> System.out.println(s));
			if (price.size() < 1) {
				driver.findElement(By.xpath("//a[@aria-label='Next']")).click();
			}
		} while (price.size() < 1);

	}

	public String getprice(WebElement s) {
		return s.findElement(By.xpath("following-sibling::td[1]")).getText();

	}