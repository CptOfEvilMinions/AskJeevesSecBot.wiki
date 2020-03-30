# Download GeoIP database
1. Go to [GeoIP](https://www.maxmind.com/en/geoip-demo) and login
1. Download GeoLite2-City
1. Place GeoLite2-City.mmdb in `AskJeevesSecBot/AskJeeves/data/GeoLite2-City.mmdb`

# Create Slack app

# Create Google Maps API key

# Configure AskJeeves
1. `cd AskJeeves`
1. `cp config/config.yaml.example cp config/config.yaml`
1. `vim cp config/config.yaml` and set:
   2. Set `Slack -> token:` to Slack token from above
    2. Set `MySQL` username, password, and expire

# Configure ButlingButler
1.
