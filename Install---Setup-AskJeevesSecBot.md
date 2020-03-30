# Download GeoIP database
1. Go to [GeoIP](https://www.maxmind.com/en/geoip-demo) and login
1. Download GeoLite2-City
1. Place GeoLite2-City.mmdb in `AskJeevesSecBot/AskJeeves/data/GeoLite2-City.mmdb`

# Create Slack app
1. Login into Slack with administrator account
1. Select "Your Apps" in the top right
1. Select "Create New App"
1. Enter `AskJeevesSecBot` into "App Name"
1. Select `<YOUR SLACK workspace>`
1. Select "Create app"

# Create Google Maps API key

# Configure and spin-up AskJeeves
## Docker setup
1. `cd AskJeevesSecBot/`
1. `vim docker-compose.yml`
1. Under `MySQL` service set `MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD`

## AskJeeves config
1. `cd AskJeevesSecBot/AskJeeves`
1. `cp config/config.yaml.example cp config/config.yaml`
1. `vim cp config/config.yaml` and set:
  1. Under `Slack` set `token` to the Slack token from above
  1. Under `MySQL` set `username`, `password`, and `expire`



## Spin up stack
1. `docker-compose up -d`

# Configure and setup ButlingButler
## Docker setup
1.

## ButlingButler config
1.

## Spin up stack
1. `docker-compose up -d`
