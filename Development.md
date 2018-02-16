## Starting the development environment:
`I'm not currently accepting pull request on this repo as I continue to figure out what I personally am wanting to do with it. But I figured I should still document this for my own purposes in the mean time`

The development environment uses `docker-compose`

`docker-compose -f docker-compose.dev.yml -d`

 This command will start the development environment. It does not run any artisan commands, and the database data is in a persisting volume. I have made the database data persistent to allow you not to have to run artisan commands everytime you start the development environment. 

 ## Running commands
 To run artisan commands you will have to interact with the container through docker-compose.

### Running migrations
    `docker-compose -f docker-compose.dev.yml run app php artisan migrate`

### Running the seeder
    `docker-compose -f docker-compose.dev.yml run app php artisan db:seed`

### Generating Key
    ` docker-compose -f docker-compose.dev.yml run app php artisan key:generate`
 

