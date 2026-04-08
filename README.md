# MongoDB Queries
Make different queries to the restaurants collection.

Lift up the container:
`docker compose up -d`

Load the .json as a collection.
`sudo docker exec -it mongolia mongoimport --db nyc --collection restaurants --file /collections/S2.04.restaurants.json --jsonArray`

Enter inside the mongosh:
`sudo docker exec -it mongolia mongosh`

Execute all the queries from outside:
`sudo docker exec -it mongolia mongoimport --db nyc --collection restaurants --file /collections/S2.04.restaurants.json --jsonArray`
