# Prerequisites
* Java 8+
* Unix based System
* bash

# Hosting
You need to download the latest release (coming soon) of the executable jar or [compile](https://github.com/enoy19/burst-mining-pool-bot/wiki/Compiling) it yourself. 
The Spring-Boot executable jar can easily be used as a Unix/Linux service. 
More information: [Installing Spring Boot Applications](https://docs.spring.io/spring-boot/docs/current/reference/html/deployment-install.html#deployment-service).

# Configuring
Create a file named `application.properties` in the same directory as the executable jar file. The property file contains information about the mining pool.

## Mining Pools
Define the profile inside the `application.properties` by setting `spring.profiles.active` to
a supported pool. Example: `spring.profiles.active=crypto-guru`.

### Currently supported pools:
* CryptoGuru Mining Pool Software (profile: **crypto-guru**)
  * cryptoguru.allminers.url - URL to the all miners table. Example: https://50-50-pool.burst.cryptoguru.org/miners

## Telegram Bot
```
bot.token=123456789:NeverShareYourToken
bot.username=MyBurstBot
```

## Donation
You may provide your burst address in the configuration.
The donation address will be displayed when the user runs /donate
```
host.donation.address=BURST-AAAA-BBBB-CCCC-DDDDD
host.donation.name=MyTelegramUserName
``` 

# Example Configuration (CryptoGuru Pool):
```
# Required Bot Configuration
bot.token=123456789:NeverShareYourToken
bot.username=MyBurstBot

# Mining Pool configuration
spring.profiles.active=crypto-guru
cryptoguru.allminers.url=https://50-50-pool.burst.cryptoguru.org/miners

# Optional donation addresses
host.donation.address=BURST-AAAA-BBBB-CCCC-DDDDD
host.donation.name=MyTelegramUserName
```



