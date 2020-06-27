```json
{
    "upload": {
        "fileLength": 6,
        "tempDir": "./temp",
        "uploadDir": "./uploads",
        "route": "/u"
    },
    "shorten": {
        "idLength": 4,
        "route": "/s"
    },
    "user": {
        "tokenLength": 32
    },
    "site": {
        "protocol": "http",
        "returnProtocol": "https",
        "ssl": {
            "key": "./ssl/server.key",
            "cert": "./ssl/server.crt"
        },
        "serveHTTPS": 8000,
        "serveHTTP": 443,
        "logRoutes": true
    },
    "administrator": {
        "password": "1234"
    },
    "orm": {
        "type": "postgres",
        "host": "localhost",
        "port": 5432,
        "username": "user",
        "password": "1234",
        "database": "typex",
        "synchronize": true,
        "logging": false,
        "entities": [
            "out/src/entities/**/*.js"
        ]
    },
    "sessionSecret": "1234",
    "saltRounds": 10, // You might get an error if its over a certain number, so choose carefully.
    "meta": {
        "favicon": "/public/assets/typex_small_circle.png",
        "title": "TypeX"
    },
    "discordWebhook": {
        "enabled": true,
        "url": "https://canary.discordapp.com/api/webhooks/id/token",
        "username": "TypeX Logs",
        "avatarURL": "https://domain/public/assets/typex_small_circle.png"
    }
}
```