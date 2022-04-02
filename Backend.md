Welcome to the Exclusive-Calculator Backend wiki!

### Backend APIs:

APIs with required information are given below.

1. GET API to fetch all the operators from the database.
```sh
curl -X GET 'http://localhost:7007/api/get-all-operators'
```
2. POST API to calculate the result.
```sh
curl -X POST 'http://localhost:7007/api/check-arithmetic-operation' \
  --header 'Content-Type: application/json' \
  -d '{
      "number1" : 1,
      "number2" : 0,
      "emoji_code" : "f09f91bd"
  }'
```

### Backend Implementations:
Backend Stacks:
1. Laravel 9.x
2. PHP 8.1
3. MySQL 8.0

In the backend implementation, `unit testing` and `(API) feature testing` are implemented. It can be checked in the backend directory with the below command.
```sh
sail artisan test
```
A bit more information regarding deployment can be found in the [Backend Readme](https://github.com/abidkhan484/Exclusive-Calculator/tree/main/backend).

Also, `repository` and `service` layers are implemented to avoid `fat controllers` where all the business logic will be in the `service layer` and database queries will be in the `repository layer`.


