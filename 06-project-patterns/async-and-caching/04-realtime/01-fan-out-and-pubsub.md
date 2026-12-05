# Fan-Out and Pub/Sub

- Multiple WebSocket gateway instances subscribe to Redis Pub/Sub (`channel:<id>`); when any API node commits a message, it publishes to Redis Pub/Sub and each gateway forwards to its connected local sockets.
