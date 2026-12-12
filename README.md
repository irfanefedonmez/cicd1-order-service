Port 8082
Order Service manages purchase order operations
other service = https://github.com/irfanefedonmez/lab1-catalog
endpoints getOrders and PostOrders
the productID filed refers to a product by catalog service but no connection yet



## SQL and Normalisation Lab

Final db<>fiddle session: https://dbfiddle.uk/L36O68Nl




## Lab 7 - Docker

### Review Questions

1. Maven package creates the JAR file that Docker
   needs to build the image.

2. An image contains the application and its
   dependencies. A container is a running instance
   of an image.

3. 8082:8082 maps the host port to the container
   port. EXPOSE alone does not publish the port.

4. Localhost inside the Order container refers to
   itself, not the Catalog container.

5. The named volume keeps the H2 database data
   after the container is removed. An in-memory
   database would lose its data.

### Docker Images

![Docker Images](images/docker-images.png)

### Persistence Test

Product ID: 1
Product Name: Laptop

The product was still available after running
docker compose down and docker compose up -d.