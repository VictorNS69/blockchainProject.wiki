On this page you will find information to deploy the entire project using docker.

***
## Table of Contents
- [Requirements](https://github.com/VictorNS69/blockchainProject/wiki/How-to-run-the-web-with-Docker#requirements)
- [Deploy](https://github.com/VictorNS69/blockchainProject/wiki/How-to-run-the-web-with-Docker#deploy)
- [The web](https://github.com/VictorNS69/blockchainProject/wiki/How-to-run-the-web-with-Docker#the-web)
- [Social Network](https://github.com/VictorNS69/blockchainProject/wiki/How-to-run-the-web-with-Docker#social-network)
   - [Run tests](https://github.com/VictorNS69/blockchainProject/wiki/How-to-run-the-web-with-Docker#run-tests)
   - [Run coverage](https://github.com/VictorNS69/blockchainProject/wiki/How-to-run-the-web-with-Docker#run-coverage)
- [Smart Contracts](https://github.com/VictorNS69/blockchainProject/wiki/How-to-run-the-web-with-Docker#smart-contracts)
   - [Run tests](https://github.com/VictorNS69/blockchainProject/wiki/How-to-run-the-web-with-Docker#run-tests-1)
   - [Run coverage](https://github.com/VictorNS69/blockchainProject/wiki/How-to-run-the-web-with-Docker#run-coverage-1)

## Requirements
To run this project with docker, you just need to install _docker_ and _docker-compose_. You can install both with the following command:
```bash
sudo apt install docker docker-compose
```

## Deploy
Just run `docker-compose up -d`. 

Once the deploy is over, you will find several containers:
- **web**: The [Django](https://www.djangoproject.com/) web application
- **db**: The [postgresSQL](https://www.postgresql.org/) database used by the web
- [**redis**](https://redis.io/): Message broker
- [**celery**](https://docs.celeryproject.org/en/stable/): Task manager queue
- [**ganache**](https://www.trufflesuite.com/ganache): Local blockchain
- **smart_contracts**: This container will be exited. It's function is to deploy the smart contracts from [blockchain](https://github.com/VictorNS69/blockchainProject/tree/master/blockchain).

## The web
If the deploy is over, just go to http://localhost:80 and enjoy this project ;-)

## Social Network
**TODO: description**

### Run tests
You can run the test with the following command:
```bash
docker exec -i web coverage run manage.py test
```

### Run coverage
You can check the coverage running the following command:
```bash
docker exec -i web coverage report
```
## Smart Contracts
**TODO: description**

### Setup for tests and coverage
You need to change the permissions of a specific file in order to run the tests and coverage:
```bash
sudo chmod 666 blockchain/build/contracts/SocialNetwork-address
```
Also, _ganache_ container needs to be running.

### Run tests
You can run the tests with the following command:
```
docker run --network="blockchainproject_net" -v `pwd`/blockchain:/blockchain/ -i smartcontracts:1.0.0 truffle test --network docker
```

### Run coverage
At the moment, you can only check the coverage if you installed the truffle project manually.

More info here:

**TODO: add link**