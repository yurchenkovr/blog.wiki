### Config-manager
The service is responsible for downloading all configs from google bucket and delivering configs to microservices.

On bucket there is one config file for each environment and is encoded using gcp KMS, so when microservice is started, first, config-manager downloads and decodes configs using `vault`.<br />
1. Starts config-manager ms
2. Starts gRPC server that will send configs and gRPC client that will send requests to server.
3. Sending request to gRPC server (filename or config that needs to be loaded)
i.e. if api ms needs configs then grpc client sends request "api.yaml"
4. gRPC server sends requested configs i.e. if gRPC client requested "api.yaml"
then api grpc server sends configs for api (including configs for logger, plans, messages, avatar)

To run in local: 
`go run cmd/config-manager/main.go -p cmd/config-manager/config/conf.local.yaml`

***
_Updated at 09.19.2019 by [Vitalii](https://github.com/yurchenkovr)_