# Welcome to the message-broker wiki!

## Vision
This project is supposed to take events or whatever objects, stores them temporarily and delivers them to clients. It will be a server application with an API to receive data, to get some maintenance information (filling level of queue, etc.).

To deliver data a client could choose from different approaches:
1. subscribe to web hook (async)
2. subscribe by providing a call back address and security token (async)
3. long polling (sync)

## Component Diagram
