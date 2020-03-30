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


