|      |     |
| --- | --- |
| Namespace | AutoWeb.Browsers.EdgeBrowser |
| Manual Download | [Microsoft Edge Web Driver](https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/) |
| Nuget | [Selenium.WebDriver.MSEdgeDriver](https://www.nuget.org/packages/Selenium.WebDriver.MSEdgeDriver) |

## Information

EdgeBrowser uses the latest chromium based edge driver. We use this as the default as it is one that comes pre-installed on many devices.

## Default

When using the default configuration you will still need to add a driver to your project. It doesn't matter if this is through Nuget or through a manual download and you placing it in a specific folder.

By default we expect `msedgedriver.exe` to be located in the root folder of your project. If you wish to change the location you must edit the `BrowserOptions` configured creating a new `PageCollection`.

