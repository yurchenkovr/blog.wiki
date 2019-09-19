# Pipeline

It is service where we upload pipelines using kubeflow's features such as `experiment`, `category`, `job` and `run`.

* `Experiment` is like a wrap where we create `runs` and `jobs`.
* `run` is our workflow with pipeline.
* `job` is scheduleworkflow - run which runs at a certain frequency.
* `category` contains controllers to attach a specific category to the pipeline. 

***
## Quiсk Start
1. Run [Config Manager](https://github.com/charlesa101/smart-api-go/wiki/Config-manager) microservice to download all configs from google bucket:<br />
`go run cmd/config-manager/main.go -p cmd/config-manager/config/conf.local.yaml`
2. Run Pipeline microservice to start:<br />
`go run cmd/pipeline/main.go -p ./config/conf.local.yaml`

***

_Updated at 09.19.2019 by [Vitalii](https://github.com/yurchenkovr)_