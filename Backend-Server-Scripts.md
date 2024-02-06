# Starting the server

`npm run dev` will run the server in development mode. This is what you would use when spinning up the server locally on your machine.

`npm run prod` will run the server in production mode. This is what should be executed by the remote server hosting our backend.

# Test

`npm run test` will run all tests.

# Linting

`npm run lint` will run the linter and perform code style/convention checks.

# Back-end docker

Go to the /back-end directory.
If you haven't build the image, run: `docker build . -t dev-app --target=dev`. This creates a development image
Then start up the container using the image: `docker run -p 3000:3000 --name dev-app-c dev-app`.
	`-p 3000:3000` maps Docker's port 3000 to our machine port 3000
	`--name dev-app-c` gives the container the name "dev-app-c"

You can re-use the same container by calling `docker start dev-app-c`.
	Or you can start it interactively: `docker start -i dev-app-c`
To stop the container, call `docker stop dev-app-c`

# Back-end + db docker

Go to the root directory (./CASI).
Run `docker compose -f docker-compose.dev.yml up`. This creates the necessary images and brings up all the required services.
For future runs, just use the same command as it'll reuse the containers.

Now to get into MySQL database, you need to have your containers up first.
Then use `docker exec -it <CONTAINER_ID> mysql -u root -p`. It will then prompt for the db password, simply input it and we're done.