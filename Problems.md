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
