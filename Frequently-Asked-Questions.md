# How do I open a terminal window on my Brewery Pi system?

<details><summary>Answer</summary>

You'll need a SSH client on your computer for this. For Windows computers we recommend [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). Once you have PuTTY installed, follow these steps:

1. Start PuTTY.
2. Enter the IP address of your Brewery Pi system and click Open.

![PuTTY](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/frequentlyAskedQuestions/puttyConfiguration.png)

3. Enter "pi", which is all lowercase, at the login prompt.

![PuTTY Login](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/frequentlyAskedQuestions/puttyLogin.png)

4. Enter the password for the pi user. The default password for the pi user is "brewery" which is all lowercase. The password will not be shown as you type it. 

![PuTTY Password](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/frequentlyAskedQuestions/puttyPassword.png)

5. If all goes well, your screen will look something like this:

![PuTTY Successful Login](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/frequentlyAskedQuestions/puttySuccessfulLogin.png)

6. At this point, you have a terminal window on your Brewery Pi system that you can execute commands on.

</details>

# What do I need to run Brewery Pi?

<details><summary>Answer</summary>

While you can run Brewery Pi on your existing computer (desktop or laptop), we recommend investing in a Raspberry Pi to run Brewery Pi on. Estimated cost is approximately $60. You can find everything you need on Amazon and will even find packaged deals for a little more money compared to if you were to buy each part separately. Here's what you'll need:

## Raspberry Pi ≈ $35

This is the computer that Brewery Pi will run on. Raspberry Pi 4 is the most recent version, however a Raspberry Pi 3 Model B or B+ will also work.

## Raspberry Pi Power Supply ≈ $10

This supplies power, from an outlet, to the Raspberry Pi. Make sure you get the right one for your Raspberry Pi version/model.

## Micro SD Card ≈ $6

This is the hard disk for the Raspbery Pi. This will store the Brewery Pi application and data. Recommended minimum size of 8 GB.

## Raspberry Pi Case ≈ $8

We all know that a brewery can be a wet and dusty environment. While a case is not necessarily required, we'd recommend one to protect your Raspberry Pi. Make sure you get the right one for your Raspberry Pi version/model.

## Micro SD Card Reader (_Optional_)  ≈ $8

You'll need to be able to install Brewery Pi on your Micro SD card. You, or someone you know, probably already have this capability. Many laptops and computers have the card readers built into them as Micro SD cards are commonly used in phones, cameras, etc. If not, you can buy a Micro SD card reader that that plugs into your computer via a USB port.

## Checklist

- [ ] Raspberry Pi ≈ $35
- [ ] Raspberry Pi Power Supply ≈ $10
- [ ] Micro SD Card ≈ $6
- [ ] Raspberry Pi Case ≈ $8
- [ ] Micro SD Card Reader (_Optional_)  ≈ $8

</details>

# What is a Lookup and why would I use it?

<details><summary>Answer</summary>

Much of the data we collect is continuous. For example, consider the Plato and pH for a fermentation. As the fermentation progresses, example readings for Plato and pH could be:

| Timestamp          | Plato | pH |
| -------------------|-------|----|
| 2019-07-04 00:08:00|12.5   |5.2 |
| 2019-07-05 00:08:00|9.9    |4.9 |
| 2019-07-06 00:08:00|6.2    |4.5 |
| 2019-07-07 00:08:00|3.2    |4.3 |

However, often, we'll want to collect nominal data, for example, the brand of a fermentation or whether or not a BBT has passed sensory evaluation, as in true or false. In Brewery Pi, we call this a "Lookup". Whenever you want to record nominal data in Brewery Pi, like Brand, Status, Pass/Fail, etc., you'll use a Lookup. 

</details>

# Your connection is not private, This site is not secure, etc. browser warnings when trying to access Brewery Pi

<details><summary>More info</summary>

Brewery Pi uses encryption via what is known as a self signed certificate that saves us all money. The problem is just about all browsers don't like this and will give you scary warning like "Attackers _might_ be trying to steal your information..." or "This _might_ mean that someone's trying to fool you or steal any info...". Rest assured, this isn't the case with Brewery Pi. Below these scary messages you'll see an option to proceed to Brewery Pi. Here is an example using Google Chrome:

![Your connection is not private](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/frequentlyAskedQuestions/yourConnectionIsNotPrivate.png)

Click "Advanced"

![Your connection is not private Advanced](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/frequentlyAskedQuestions/yourConnectionIsNotPrivateAdvanced.png)

Click "Proceed to..."

![Your connection is not private Proceed](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/frequentlyAskedQuestions/yourConnectionIsNotPrivateProceed.png)

You'll then see the Brewery Pi app.

![Brewery Pi Home](https://github.com/DeschutesBrewery/brewerypi/blob/master/docs/images/gitHubWiki/frequentlyAskedQuestions/breweryPiHome.png)

</details>
