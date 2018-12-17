# REST layer

Only entity Excursion and it's operations are exposed.

## Running:
```
mkdir orangeTravelAgency-rest
cd orangeTravelAgency-rest
git clone https://github.com/filipceko/PA165OrangeTravelAgency.git
cd PA165OrangeTravelAgency/
module add maven
mvn clean install
cd TravelAgency-rest
mvn cargo:run
```

## Testing functionality:
### Check that you can interact with the REST API by:
```
curl -i -X GET http://localhost:8080/pa165/rest/
```

### Get all excursions by:
```
curl -i -X GET http://localhost:8080/pa165/rest/excursions/
```

### Get excursion by id:
```
curl -i -X GET http://localhost:8080/pa165/rest/excursions/{id}
```
For example get excursion with id=1:
 ```
curl -i -X GET http://localhost:8080/pa165/rest/excursions/1
```

### Delete excursion by given id for example by:
```
curl -i -X DELETE http://localhost:8080/pa165/rest/excursions/2
```

### Create new excursion for example by:
```
curl -X POST -i -H "Content-Type: application/json" --data '{"description":"ABCDEFGH","destination":"Milano","price":"2","excursionDate":"2018-12-23","durationMinutes":"6","tripId":"1"}' http://localhost:8080/pa165/rest/excursions/create
```

### Edit excursion for example by:
```
curl -X POST -i -H "Content-Type: application/json" --data '{"id":"1","description":"ABCDEFGH","destination":"Milano","price":"2","excursionDate":"2018-12-23","durationMinutes":"6","tripId":"1"}' http://localhost:8080/pa165/rest/excursions/edit
```