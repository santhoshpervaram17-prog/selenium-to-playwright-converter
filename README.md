# ⚡ Selenium → Playwright Converter

A free, offline, browser-based tool to convert Selenium scripts to Playwright — instantly. No API key. No server. No npm install. Just open `selenium-to-playwright.html` in any browser.

<img width="1882" height="991" alt="image" src="https://github.com/user-attachments/assets/7485e3ea-4d61-4175-82ad-02ee4b073f80" />


## 🚀 Features

- **100% Offline** — pure HTML + JavaScript, zero dependencies
- **4 Output Languages** — TypeScript, JavaScript, Python, Java
- **40+ Conversion Rules** — covers all real-world Selenium patterns
- **Conversion Summary** — shows every change made with before/after
- **Built-in Examples** — SauceDemo Java, Login flow, Form fill, Waits, XPath

## 🔄 What Gets Converted

| Selenium | Playwright |
|---|---|
| `By.id("x")` | `locator("#x")` |
| `By.cssSelector("x")` | `locator("x")` |
| `By.xpath("x")` | `locator("xpath=x")` |
| `By.className("x")` | `locator(".x")` |
| `By.linkText("x")` | `getByRole("link", {name: "x"})` |
| `sendKeys("x")` | `fill("x")` |
| `getText()` | `textContent()` |
| `isDisplayed()` | `isVisible()` |
| `WebDriverWait` + `ExpectedConditions` | Playwright auto-wait |
| `Assert.assertTrue()` | `assertThat().isVisible()` |
| `Assert.assertEquals()` | `assertThat().isEqualTo()` |
| `@BeforeMethod` / `@AfterMethod` | `@BeforeEach` / `@AfterEach` |
| `WebDriver` / `WebElement` | `Page` / `Locator` |
| `driver.get()` | `page.navigate()` / `page.goto()` |
| `driver.quit()` | `browser.close()` |
| `Thread.sleep()` | `page.waitForTimeout()` |
| Selenium imports | Playwright imports (auto-added) |

## 🛠️ Usage

1. Download `selenium-to-playwright.html`
2. Open it in any browser (Chrome, Firefox, Edge)
3. Paste your Selenium script or load a built-in example
4. Select your output language
5. Click **⚡ Convert**
6. Copy the result!

## 📋 Supported Input Languages

- Java (TestNG / JUnit)
- Python (pytest + selenium)
- JavaScript (Mocha / plain)

## 📦 No Installation Required
```bash
# Option 1: Just open the file
double-click selenium-to-playwright.html

# Option 2: Serve locally (optional)
python -m http.server 8080
# then visit http://localhost:8080/selenium-to-playwright.html
```

## 🤝 Contributing

Found a Selenium pattern that isn't handled? Open an issue or PR — adding a new rule takes about 3 lines of code.

## 📄 License

MIT — free to use, modify, and share.
