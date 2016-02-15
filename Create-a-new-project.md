# How to create a project with Docker (Kitematic)

1. Create a folder wherever you want on your computer : let's call it `ror` for the sake of the example
2. Launch the Docker CLI (bottom left)
3. Navigate to your `ror` folder and drop this file in it : https://gist.github.com/greut/8268bee00c23908df0db
4. Run the following command, still from within your `ror` folder : `docker-compose.exe up -d`
5. If run for the first time, it will download a bunch of things, and then create multiple containers in Docker
6. Get in your web container by running : docker.exe exec -it <ror>_web_1 /bin/bash, where <ror> has to be replaced with the name of your folder
7. You might want to switch user (though this is not madatory) : `su ruby`
8. Navigate to your application folder which is `/usr/src/app` by default. If not, check the `web: -> volumes:` data in your yml file
9. Create a new empty rails project with : `rails new . database=<dbname>` (you may change the dest folder and might want to choose the operating database for your project)