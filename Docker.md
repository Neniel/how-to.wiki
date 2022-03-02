# How to install MongoDB on Docker:
## Requirements:

1. Docker must be installed on your computer

## Steps:
1. Run the command below to get the latest `mongodb` docker image:

<code>sudo docker pull mongo</code>

2. Run the command below to start a new container called `my_mongodb_instance` on port 27017

<code>sudo docker run -p 27017:27017 --name my_mongodb_instance -d mongo</code>

3. Run the command below to access the container:

<code>sudo docker exec -it my_mongodb_instance bash</code>

4. The command below has to be run inside the container to start working with the database:

<code>mongosh</code>
