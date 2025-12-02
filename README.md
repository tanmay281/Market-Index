# AEM Market Data Component

Displays world market indices in a sortable table with auto-refresh.

## Setup

### Deploy
cd core
mvn clean install -PautoInstallBundle

cd ../ui.apps
mvn clean install -PautoInstallPackage

### Test Mode (Quick Demo)
1. Add component to page
2. Select "Test Mode" in dialog
3. Save

### Alpha Vantage API (Real Data)
1. Get API key: https://www.alphavantage.co/support/#api-key
2. Configure in AEM: http://localhost:4502/system/console/configMgr
3. Find "Alpha Vantage Financial Data Service"
4. Add key, enable, save

## Data Sources

- **Test Mode:** Sample data, no setup
- **Alpha Vantage:** Real-time data (free 500 calls/day)
- **Google Finance:** Doesn't work (needs JavaScript execution)

## Endpoints

- `/bin/threedigital/marketdata?mode=test`
- `/bin/threedigital/marketdata?mode=api`
- `/bin/threedigital/marketdata?mode=google`

## Troubleshooting

API issues: Check key in OSGi config  
Empty data: Use Test Mode or API  
Auto-refresh: Set interval >= 30 seconds

## How to build

To build all the modules run in the project root directory the following command with Maven 3:

    mvn clean install

To build all the modules and deploy the `all` package to a local instance of AEM, run in the project root directory the following command:

    mvn clean install -PautoInstallSinglePackage

Or to deploy it to a publish instance, run

    mvn clean install -PautoInstallSinglePackagePublish

Or alternatively

    mvn clean install -PautoInstallSinglePackage -Daem.port=4503

Or to deploy only the bundle to the author, run

    mvn clean install -PautoInstallBundle

Or to deploy only a single content package, run in the sub-module directory (i.e `ui.apps`)

    mvn clean install -PautoInstallPackage

