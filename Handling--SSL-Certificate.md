## Use DesiredCapability (Deprecated) Or FirefoxOptions/ChromeOptions

### Chrome
`
DesiredCapabilities cap = new DesiredCapabilities();

cap.setAcceptInsecureCerts(true);
		
ChromeOptions chromeOpt = new ChromeOptions();

chromeOpt.merge(cap);
		
driver = new ChromeDriver(chromeOpt);
`
### FireFox
`

FirefoxOptions firefoxOpt = new FirefoxOptions();

firefoxOpt.setAcceptInsecureCerts(true);

driver = new FirefoxDriver(firefoxOpt);
`

