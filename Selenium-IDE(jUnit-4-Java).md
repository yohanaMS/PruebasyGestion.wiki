package com.example.tests;

import com.thoughtworks.selenium.Selenium;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.WebDriver;
import com.thoughtworks.selenium.webdriven.WebDriverBackedSelenium;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import static org.junit.Assert.*;
import java.util.regex.Pattern;
import static org.apache.commons.lang3.StringUtils.join;

public class jUnit {
	private Selenium selenium;

	@Before
	public void setUp() throws Exception {
		WebDriver driver = new FirefoxDriver();
		String baseUrl = "http://automationpractice.com/index.php";
		selenium = new WebDriverBackedSelenium(driver, baseUrl);
	}

	@Test
	public void testJUnit() throws Exception {
		selenium.open("/index.php");
		selenium.click("id=search_query_top");
		selenium.type("id=search_query_top", "chiffon dress");
		selenium.click("name=submit_search");
		selenium.waitForPageToLoad("30000");
		selenium.click("//div[@id='center_column']/ul/li/div/div[2]/div[2]/a/span");
		selenium.click("//div[@id='layer_cart']/div/div[2]/div[4]/span/span");
		selenium.type("id=search_query_top", "Blouse");
		selenium.click("name=submit_search");
		selenium.waitForPageToLoad("30000");
		selenium.click("//div[@id='center_column']/ul/li/div/div[2]/div[2]/a/span");
		selenium.click("//div[@id='layer_cart']/div/div[2]/div[4]/a/span");
		selenium.waitForPageToLoad("30000");
		selenium.click("css=i.icon-plus");
		selenium.click("css=#cart_quantity_down_2_7_0_0 > span > i.icon-minus");
		selenium.click("//div[@id='center_column']/p[2]/a/span");
		selenium.waitForPageToLoad("30000");
	}

	@After
	public void tearDown() throws Exception {
		selenium.stop();
	}
}
