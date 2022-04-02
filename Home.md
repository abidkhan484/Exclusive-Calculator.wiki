Welcome to the Exclusive-Calculator wiki!


The project is implemented with the below tech stacks.
1. [Laravel 9 as backend](https://github.com/abidkhan484/Exclusive-Calculator/wiki/Backend)
2. [React JS as frontend](https://github.com/abidkhan484/Exclusive-Calculator/wiki/Frontend)

It is easier to combine `backend` and `frontend` in the same repository for a small team with a small project. But really difficult to manage for a mid/ large project. Because Git commits of `backend` and `frontend` will be combined in all the branches. And it is relatively difficult to comply Git workflow. But in this case, It is relatively less required. 

There are two different `docker-compose.yml` files in the backend and frontend. Also, two different applications run on different ports.
1. Backend runs on the 7007 port which exposes the APIs.
2. Frontend runs on the 7777 port which is the client-facing app.

The backend `docker-compose.yml` file contains two different images. One for the application that has `PHP`, `Nginx` and another for the `MySQL`.

#### Thought Process:
Initially, the hexadecimal value of the `emoji_code` is inserted into the database by the [manual SQL query](https://github.com/abidkhan484/Exclusive-Calculator/tree/main/backend#insert-data-inside-database). But it is recommended to create an admin panel to manage the emoji codes.
Then, the frontend application pulls data of operators using the [get-all-operators](https://github.com/abidkhan484/Exclusive-Calculator/wiki/Backend#backend-apis) API. And display the emoji by updating the `emoji_code` of the hexadecimal value to utf8.