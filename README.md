# Requirements

To run this project, you need:

- **Ubuntu 20.04+** (recommended) **Or Can also work with windows WSL(Windows Subsystem for Linux).**
- **Docker**
- **Ngrok**
- **Ngrok account** (free tier works)
- **Ngrok auth token**
- Basic terminal access and **sudo privileges**
- Card Details **(nothing will be charged — required only for usage beyond the free tier)**
---

# Installing Docker & Ngrok on Ubuntu

## 1. Update System Packages

sudo apt update && sudo apt upgrade -y

## 2. Installing Docker
Use the link below on a guide how to install Docker properly on a Linux system. 

**[Docker Install](https://docs.docker.com/engine/install/ubuntu/)**

Please **follow** the steps as listed.

## 3. Installing Ngrok
Use the link below on a guide how to install Ngrok properly on a Linux system.

**[Ngrok Install](https://ngrok.com/docs/guides/device-gateway/linux)**

Please **follow** the steps as listed.

> Note:
You do not need to add your Ngrok authtoken during installation.  
You can pass it directly when running the Docker container.

# Setup Docker Container

## Setting up a Dockerfile
Create a file named Dockerfile with the following code:

```dockerfile
FROM debian:latest

RUN apt-get update && \
    apt-get install -y build-essential wget unzip && \
    rm -rf /var/lib/apt/lists/*

# Install ngrok
RUN wget https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-stable-linux-amd64.zip && \
    unzip ngrok-stable-linux-amd64.zip && \
    mv ngrok /usr/local/bin/ngrok && \
    rm ngrok-stable-linux-amd64.zip

WORKDIR /app

COPY csapp.c csapp.h server.c start.sh ./

RUN gcc -o server server.c csapp.c -pthread

ENV PORT=8080
ENV NGROK_AUTHTOKEN=""

EXPOSE 8080

RUN chmod +x start.sh

CMD ["./start.sh"]
```

**This is an example please adjust as needed.**

Another file named start.sh:
```dockerfile
#!/bin/sh

PORT=${PORT:-8080}

./server "$PORT" &

ngrok tcp "$PORT"
```

**This is an example please adjust as needed.**

## Make a Ngrok account for the auth token.
Now, before you proceed we will need an Ngrok auth token which we can find in the nrok dashboard after you make an account on **[Ngrok](https://dashboard.ngrok.com/signup)**.

After, you make an account go to the dashboard and copy your auth token.(it should a long string with random characters)

# Running the container
Build your docker image:
```docker
sudo docker build -t demo .
```
Run the conatiner:
```docker
sudo docker run -it \
  -e NGROK_AUTHTOKEN=<your_token> \
  demo
```
>Important Notes:
After running it for the first time, it will ask you to add a card to your Ngrok services. A card can be added on ngrok's website where you got the auth token from. This is just if you use more than the free tier (250 hour of free hosting). 
**There are free alternatives like cloudeflared but they don't support raw tcp. Also, their could be free services which support tcp, but I couldn't find any easy ones like ngrok**.
After, all adding the card details. Run it again and it should run and display the domain and the port needed to connect to the server.

I recommend to only run the server when you wanna demo your project to someone.

## Stopping the Container
After you are done with your demo, you can shut down the container with the following code:
```docker
docker ps
docker stop <container_id>
```

# Security Notes

Since you’re exposing a raw TCP server to the internet:

Only run the tunnel when needed

Do not expose sensitive services

Ngrok URLs are public and guessable

Avoid running this setup 24/7

This protects you from accidentally leaving something open.
