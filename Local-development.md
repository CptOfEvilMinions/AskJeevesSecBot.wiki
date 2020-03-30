# Init project
1. `cd AskJeevesSecBot`
1. `go mod init github.com/CptOfEvilMinions/AskJeevesSecBot`

## Spin up Docker stack
1. `cd AskJeevesSecBot`
1. `docker-compose -f docker-compose-dev.yml up`

## Build project
### macOS
1. `brew install librdkafka pkg-config`
1. `cd AskJeevesSecBot/AskJeeves`
1. `brew install librdkafka pkg-config`
1. `go build -o AskJeevesSecBot main.go`

### Ubuntu
1. `apt-get update -y. && apt-get install librdkafka-dev -y`
1. `cd AskJeevesSecBot/AskJeeves`
1. `go build -o AskJeevesSecBot main.go`

## Test stack
1. `docker run -it --net askjeevessecbot_logging-backend ubuntu:18.04 bash`
1. `logger -n 10.150.100.210 -P 1514 --rfc3164 -t 'openvpn' "128.101.101.101:56555 [testuser] Peer Connection Initiated with [AF_INET]128.101.101.101:56555"`


