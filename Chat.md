# Chat

This is chat implementation using [Gorilla WebSocket](https://github.com/gorilla/websocket).

When you join the chat, you can:
 * Send messages;
 * Сheck your correspondence history;
 * Block/Unblock users;
 * Upload images.

***
## Quiсk Start
1. Run [Config Manager](https://github.com/charlesa101/smart-api-go/wiki/Config-manager) microservice to download all configs from google bucket:<br />
`go run cmd/config-manager/main.go -p cmd/config-manager/config/conf.local.yaml`
2. Run Chat microservice to start:<br />
`go run cmd/chat/main.go -p ./config/conf.local.yaml`

***

_Updated at 09.19.2019 by [Vitalii](https://github.com/yurchenkovr)_