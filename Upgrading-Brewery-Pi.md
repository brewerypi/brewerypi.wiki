# Compatibility

Brewery Pi releases are named using a method called [Semantic Versioning](https://semver.org/) and start with a 'v' followed by a major version number, period, minor version number, period and finally a patch version number. So for example, consider v1.0.2 which has a major version of '1', a minor version of '0' and a patch version of '2'. The biggest thing to know about how versions in Brewery Pi are named is that the version you are running and the version you want to upgrade to, must have the same major version to upgrade (or downgrade) successfully.

# Versions

## What version of Brewery Pi am I using?

To see what version of Brewery Pi you're currently running, open the Brewery Pi app in your web browser. You'll see the current version following the Brewery Pi header as shown here:

![Brewery Pi Version](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/upgradingBreweryPi/breweryPiVersion.png)

## What is the latest version of Brewery Pi?

The latest version of Brewery Pi can be found at [https://github.com/DeschutesBrewery/brewerypi/releases/latest](https://github.com/DeschutesBrewery/brewerypi/releases/latest) and will look something like this:

![Latest Brewery Pi Version](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/upgradingBreweryPi/latestVersion.png)

## Where can I find a list of all Brewery Pi versions?

A list of all Brewery Pi versions can be found here: [https://github.com/DeschutesBrewery/brewerypi/releases](https://github.com/DeschutesBrewery/brewerypi/releases).

## How can I get notified when new versions of Brewery Pi are released?

The easiest way to do this is to:

1. Create an account on [GitHub](https://github.com).
2. Navigate to the [Brewery Pi](https://github.com/DeschutesBrewery/brewerypi) on GitHub.
3. Click on Watch and select either "Releases only" or "Watching" as shown below:

![Watch Brewery Pi on GitHub](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/upgradingBreweryPi/watch.png)

# Upgrading (or downgrading)

To upgrade follow the following steps:

1. Know the version you want to upgrade to. For this example, let's assume it is "v1.3.1".
2. Open a terminal window on your Brewery Pi. See [How do I open a terminal window on my Brewery Pi system?](https://github.com/DeschutesBrewery/brewerypi/wiki/Frequently-Asked-Questions#how-do-i-open-a-terminal-window-on-my-brewery-pi-system) for how to do this.
3. Stop the Brewery Pi app by executing the following command:

`sudo supervisorctl stop brewerypi`

![Stop Brewery Pi](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/upgradingBreweryPi/stopBreweryPi.png)

4. Change to the brewerypi directory by executing the following command:

`cd brewerypi`

![Change Directory](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/upgradingBreweryPi/changeDirectory.png)

5. Update the list of versions available on your Brewery Pi system by executing the following command:

`git pull`

![Git Pull](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/upgradingBreweryPi/gitPull.png)

6. Load the version of Brewery Pi you want to upgrade to, in this example v1.3.1, by executing the following command:

`git checkout v1.3.1`

![Git Checkout](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/upgradingBreweryPi/gitCheckout.png)

7. Start Brewery Pi by executing the following command:

`sudo supervisorctl start brewerypi`

![Start Brewery Pi](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/upgradingBreweryPi/startBreweryPi.png)

8. Confirm you are running the upgraded version by pulling up the Brewery Pi app in your browser. See [What version of Brewery Pi am I using?](https://github.com/DeschutesBrewery/brewerypi/wiki/Upgrading-Brewery-Pi#what-version-of-brewery-pi-am-i-using) for more details on how to check this.

9. Logout of the terminal window by executing the following command:

`logout`

![Logout](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/upgradingBreweryPi/logout.png)
