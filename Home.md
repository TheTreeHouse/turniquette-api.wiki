Welcome to the turniquette wiki!

## Setting up

1. Install [docker](https://docs.docker.com/installation)
2. Install [Azk](http://docs.azk.io/en/installation)
3. Run docker service
4. Go to the project folder. _e.g. ~/workspace/turniquette-api_
5. Run `azk start mongodb` to download the mongodb image from dockerhub and run the container.
6. Run `azk shell turniquette` to download the ruby image from dockerhub and open a shell on the container.
7. Run `bundle && bundle exec rake db:setup` to prepare the system. (This could take a while)
8. Run `exit` to close the shell.
9. Run `azk start turniquette -vv` to run the application.

## Next start up

To start the application up the next times, it only needs to run `azk start -vv`. It will start mongodb as dependency and turniquette.

