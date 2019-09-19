# API

API is our main microservice. It contains a significant part of all functionality.

Here are the controllers responsible for: activity, authorization, changing email and phone number, cloud gcp / aws credentials, confirming of some actions, inviting, notifications, organization, changing password, project and project member management, subscription, team/team member management, and user functionality.

***

## Quiсk Start
1. Run [Config Manager](https://github.com/charlesa101/smart-api-go/wiki/Config-manager) microservice to download all configs from google bucket:<br />
`go run cmd/config-manager/main.go -p cmd/config-manager/config/conf.local.yaml`
2. Run API microservice to start:<br />
`go run cmd/api/main.go -p ./config/conf.local.yaml`

***

_Updated at 09.19.2019 by [Vitalii](https://github.com/yurchenkovr)_