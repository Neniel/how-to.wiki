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
