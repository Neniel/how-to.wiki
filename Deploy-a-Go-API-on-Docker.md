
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
