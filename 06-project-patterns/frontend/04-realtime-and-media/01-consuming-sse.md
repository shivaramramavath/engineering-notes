# Consuming Server-Sent Events (SSE)

- Ideal for **server → client** one-way streams (AI token streaming, live job logs, notifications) over standard HTTP.
- Built-in `Last-Event-ID` header lets the server resume seamlessly after network drops; close the stream cleanly on component unmount.
