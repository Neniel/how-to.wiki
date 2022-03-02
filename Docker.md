# How to install MongoDB on Docker
## Requirements

1. Docker must be installed on your computer

## Steps
1. Run the command below to get the latest `mongodb` docker image:

```
sudo docker pull mongo
```

2. Run the command below to start a new container called `my_mongodb_instance` on port 27017

```
sudo docker run -p 27017:27017 --name my_mongodb_instance -d mongo
```

3. Run the command below to access the container:

```
sudo docker exec -it my_mongodb_instance bash
```

4. The command below has to be run inside the container to start working with the database:

```
mongosh
```

***

# How to deploy a Go API on Docker

## Requirements
1. Docker must be installed on your machine

## Steps
1. Inside your project's folder, where your `main.go` file is, create a file named as `DOCKERFILE`
2. Follow the template below for basic DOCKERFILE configuration:

```
# syntax=docker/dockerfile:1

FROM golang:1.16-alpine

WORKDIR /app

COPY go.mod ./
COPY go.sum ./
RUN go mod download

COPY *.go ./
COPY . ./

RUN go build -o /your-app-executable-name

EXPOSE 8080

CMD [ "/your-app-executable-name" ]
```

3. Run the command below to generate the image of your application:

```
docker build --tag your-app-image-name .
```

4. Once the image has been generated, run the command below to run a container on port 8080 with named `your-app` with the image `your-app-image-name` created in the previous step:

```
docker run -d -p 8080:8080 --name your-app your-app-image-name
```