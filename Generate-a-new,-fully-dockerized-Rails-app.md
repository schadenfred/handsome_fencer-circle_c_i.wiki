Once you've successfully installed Docker, Docker Compose, ruby, and HFCI, you can generaate a new, fully dockerized Rails app with the files you need for continuous integration with CircleCI, deployment to Digital Ocean, and setting up an SSL certificate using LetsEncrypt:

```bash
$ handsome_fencer-circle_c_i dockerize
```

You'll first be prompted for the name of your app. If you'd like to call your app "Sooperdooper" you can do:

```
Name of your app: sooperdooper
``` 

The next prompt will ask you for the ip address of your server. 

```
ip address of your server 
```

If you already know the ip address of your server, great. If you don't, please follow these instructions to set up a server on Digital Ocean:


2) Ask Docker to use Rails to generate our dockerized Rails app:

```bash
$ docker-compose run app rails new .
```

If you're on a linux machine, you may need to chown the newly created files:

```bash
$ sudo chown <username><user group> -R .
```

If that doesn't work, Docker's [documentation](https://docs.docker.com/install/linux/linux-postinstall/#manage-docker-as-a-non-root-user) should get you pointed in the right direction.

3) Ask Docker to build the necessary images for our app and spool up containers using them:

```bash
$ docker-compose up --build
 ```

4) Ask Docker to set up our database bye executing the following commands within the container for our Rails app:

 ```bash
 $ docker-compose exec app bin/rails db:create db:migrate
  ```

You should now be able to see the Rails welcome screen upon clicking [http://localhost:3000/](http://localhost:3000/).
