Welcome to the sockshop-java wiki!

# Inspiration
This project is based on the https://github.com/microservices-demo/microservices-demo Sock Shop, and aims to be the Spring Boot / Java version of said project. The original project (OP) had noble goals of showing that one major benefit of using microservices is that you can make multiple different subprojects aka services work together seamlessly regardless of the programming language. As such, the OP has services written in Go, Java, etc.

# Components

The instructions for running the base project using docker-compose are here: https://microservices-demo.github.io/deployment/docker-compose.html

Based on the docker-compose.yml file, the components (aka services) are:

  - front-end
    - the frontend application for all microservices
    - image: weaveworksdemos/front-end:0.3.12
  - edge-router
    - image: weaveworksdemos/edge-router:0.1.1
  - catalogue
    - serves the API for the items in the shop
    - image: weaveworksdemos/catalogue:0.3.5
  - catalogue-db
    - contains data served by catalogue
    - image: weaveworksdemos/catalogue-db:0.3.0
  - carts:
    - image: weaveworksdemos/carts:0.4.8
  - carts-db:
    - image: mongo:3.4
  - orders:
    - image: weaveworksdemos/orders:0.4.7
  - orders-db:
    - image: mongo:3.4
  - shipping:
    - image: weaveworksdemos/shipping:0.4.8
  - queue-master:
    - image: weaveworksdemos/queue-master:0.3.1
  - rabbitmq:
    - image: rabbitmq:3.6.8
  - payment:
    - image: weaveworksdemos/payment:0.4.3
  - user:
    - image: weaveworksdemos/user:0.4.4
  - user-db:
    - image: weaveworksdemos/user-db:0.4.0
  - user-sim:
    - image: weaveworksdemos/load-test:0.1.1

# [Dev Notes](https://github.com/bytehala/sockshop-java/wiki/Dev-Notes)
Read the day-based dev notes if you're interested about how this project progressed from the start.
