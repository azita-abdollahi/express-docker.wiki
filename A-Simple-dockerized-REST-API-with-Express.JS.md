## A Simple dockerized REST API with Express.JS

This is a dockerized sample to build a very simple [`CRUD`](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) [`Rest API`](https://www.geeksforgeeks.org/rest-api-introduction/) using `NodeJs`, [`ExpressJs`](https://www.npmjs.com/package/express) & [`MongoDB`](https://www.mongodb.com/what-is-mongodb) (using [`mongoose`](https://www.npmjs.com/package/mongoose)) & [`mongo-express`](https://github.com/mongo-express/mongo-express) (Web-based MongoDB admin interface, written with Node.js and express) & [`Nginx`](https://nginx.org/en/)as a proxy web server.

- Create new application with `NodeJs`:

  ```shell
  npm init 
  ```

  This will **initialize a new project** for you and it’s going to ask you a few questions about your project.

  You can skip all questions by adding the “-y” flag like in the example below:

  ```shell
  npm init -y
  ```

  you should see a file called `package.json` in your project folder.

  we can use [`nodemon`](https://www.npmjs.com/package/nodemon) for automatically restarting the node application:

  ```json
  "start": "nodemon index.js"
  ```

  `Package.json`:

  ```json
  {
    "name": "express_mongo_project",
    "version": "1.0.0",
    "description": "simple rest api project with express and mongodb",
    "main": "index.js",
    "scripts": {
      "test": "echo \"Error: no test specified\" && exit 1",
      "start": "nodemon index.js",
    },
    "keywords": [],
    "author": "",
    "license": "ISC",
    "dependencies": {
      "config": "^3.3.7",
      "cors": "^2.8.5",
      "express": "^4.18.1",
      "mongoose": "^6.4.1"
    },
    "devDependencies": {
      "nodemon": "^2.0.18"
    }
  }
  ```

  **Note** versions may change in the future.

  Creating main application file index.js:

  ```javascript
  const express= require("express")
  const cors= require("cors")
  const config= require("config")
  const routes= require('./server/routes/movieRouter')
  let app= express()
  let port= process.env.PORT|| config.get("PORT")
  app.use(cors("*"))
  app.use(express.json())
  app.use(express.urlencoded({extended: true}))
  
  app.use('/',routes)
  app.listen(port, () => console.log(`Movie Service Running at Port http://192.168.64.128: ${port} `))
  ```

  [`config`](https://www.npmjs.com/package/config):

   It lets you define a set of default parameters, and extend them for different deployment environments

   to configure environment variable, edit the default config file in your application root directory.

  

  ```shell
  $mkdir config
  $vim config/default.json
  ```

  And write your own environment variables that you need for the program:

  ```json
  {
      "PORT": 3000,
      "MONGO_URI": "mongodb://mongodb:27017/mytestdb",
      "MONGO_USERNAME": "root",
      "MONGO_PASSWORD": "root"
  
  }
  ```

  Define Routes

  ```js
  //./server/routes/movieRouter
  const express= require("express")
  const router= express.Router()
  const movieRouter= require('../controllers/movieController')
  router.get("/api/movies/", movieRouter.listMovies)
  router.post("/api/movies", movieRouter.insertMovie)
  router.post("/api/update", movieRouter.updateSingleMovie)
  router.post("/api/delete", movieRouter.deleteSingleMovie)
  module.exports = router
  ```

- **setup new database:**

  use docker compose, mongo image (database) and mongo-express(Web-based MongoDB admin interface to manage mongo database) to setup mongoDB.

  ```yaml
  mongodb:
      image: mongo:4.2
      container_name: mongodb
      networks:
        - api-net
      env_file: ./mongo_env
      volumes:
        - ./mongo-data:/data/db
  mongo-express:
      image: mongo-express:0.54.0
      container_name: mongo-express
      depends_on:
        - mongodb
      networks:
        - api-net
      env_file: ./mongo-express_env
      volumes:
        - ./mongo-express-data:/data/db
  ```

  mongo_env:

  ```shell
  MONGO_INITDB_ROOT_USERNAME=root
  MONGO_INITDB_ROOT_PASSWORD=root
  ```

  mongo-express_env:

  ```shell
  ME_CONFIG_MONGODB_SERVER=mongodb
  ME_CONFIG_MONGODB_URL=mongodb://root:root@mongodb:27017/mytestdb
  ME_CONFIG_MONGODB_ADMINUSERNAME=root
  ME_CONFIG_MONGODB_ADMINPASSWORD=root
  ME_CONFIG_BASICAUTH_USERNAME=admin
  ME_CONFIG_BASICAUTH_PASSWORD=admin
  ME_CONFIG_MONGODB_ENABLE_ADMIN=true
  ```

  Create database connection file

  ```js
  //./server/models/db.js
  const mongoose= require("mongoose")
  const config = require("config");
  mongoose.connect(process.env.MONGO_URI || config.get("MONGO_URI"),
  {
    auth: {
      username: config.get("MONGO_USERNAME"),
      password: config.get("MONGO_PASSWORD"),
    },
    authSource: "admin",
    useNewUrlParser: true,
    useUnifiedTopology: true,
  })
  let conn = mongoose.connection;
  conn.on('error', console.error.bind(console, 'connection error'));
  conn.once('open', function(){
    console.log('Connected')
  });
  ```

  Create movie model:

  ```js
  //./server/models/movie.js:
  const mongoose= require("mongoose");
  const schema= mongoose.Schema;
  let movieSchema= new schema(
      {
          name: {type: String, required: true},
          description: {type: String, default: ""},
          category: [{type: String, required: true}],
          createdDate: { type: Date, default: Date.now}
      }
  );
  movieSchema.index({name: 1});
  module.exports= mongoose.model("Movie", movieSchema);
  ```

  Create controller actions:

  ```js
  //./server/controllers/movieController.js:
  require('../modells/db')
  const Movie= require('../modells/movie')
  
  exports.listMovies= async(req, res)=> {
      let count= req.body.count;
      let pageNum= req.body.pageNum;
      let movies= await Movie.find({}).skip(count*pageNum).limit(count)
      res.status(200)
      let response = {}
      response.success = true;
      response.message = `Movies List Success`;
      response.result = movies
      res.send(response)
  }
  
  exports.insertMovie= async(req, res)=> {
      let newMovie= new Movie(
          {
              name: req.body.name,
              description: req.body.description,
              category: req.body.category
          }
      );
      await newMovie.save();
      res.status(200)
      let response = {}
      response.success = true;
      response.message = `insert movie Success`;
      response.result = newMovie
      res.send(response)
  }
  exports.updateSingleMovie= async(req, res)=> {
      let updateMovie= await Movie.updateOne(
          {_id: req.body.id},
          {
              name: req.body.name,
              description: req.body.description,
              category: req.body.category
          },
          {multi: true}
      );
      res.status(200)
      let response = {}
      response.success = true;
      response.message = `update movie Success`;
      response.result = updateMovie
      res.send(response)
  }
  exports.deleteSingleMovie= async(req, res)=> {
      let deleteMovie= await Movie.findOneAndDelete(
          {_id: req.body.id}
      );
      res.status(200)
      let response = {}
      response.success = true;
      response.message = `delete movie Success`;
      response.result = deleteMovie
      res.send(response)
  }
  ```

- `docker-compose.yml`:

  ```yaml
  version: "3"
  services:
    mongodb:
      image: mongo:4.2
      container_name: mongodb
      networks:
        - api-net
      env_file: ./mongo_env
      volumes:
        - ./mongo-data:/data/db
    backend:
      image: backend-express
      container_name: backend-container
      build: 
        context: .
      depends_on:
        - mongodb
      networks: 
        - api-net
    mongo-express:
      image: mongo-express:0.54.0
      container_name: mongo-express
      depends_on:
        - mongodb
      networks:
        - api-net
      env_file: ./mongo-express_env
    nginx: 
      image: nginx:1.21
      container_name: nginx_proxy
      restart: on-failure
      depends_on:
        - backend
      networks: 
        - api-net
      ports:
        - "8080:8080"
        - "8081:8081"
      volumes:
        - ./conf.d/:/etc/nginx/conf.d/
  networks:
    api-net:
  ```

  Use Nginx proxy server 

  ```shell
  $mkdir conf.d
  $cd conf.d
  $vim sites.conf
  ```

  `sites.conf`:

  ```shell
  server {
    listen 8080;
    server_name _;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Robots-Tag none;
    add_header X-Download-Options noopen;
    add_header X-Permitted-Cross-Domain-Policies none;
    add_header Referrer-Policy no-referrer;
    proxy_hide_header X-Frame-Options;
  
    location / {
      proxy_pass http://backend:3000/;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
  }
  server {
    listen 8081;
    server_name _;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Robots-Tag none;
    add_header X-Download-Options noopen;
    add_header X-Permitted-Cross-Domain-Policies none;
    add_header Referrer-Policy no-referrer;
    proxy_hide_header X-Frame-Options;
  
    location / {
      proxy_pass http://mongo-express:8081/;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
  }
  ```

  `Dockerfile`:

  ```dockerfile
  FROM node:14 
  WORKDIR /app
  COPY package*.json ./
  RUN npm install
  COPY . .
  EXPOSE 3000
  CMD ["npm", "run", "start"]
  ```

- **RUN Application:**

  for run application run these commands:

  ```shell
  #check the configuration of docker-compose.yml
  $docker-compose config
  #build 
  $docker-compose build
  #run containers
  $docker-compose up -d
  #run + build
  $docker-compose up -d --build
  #check docker compose process
  $docker-compose ps
  #check logs of services
  $docker-compose logs 
  #following the logs
  $docker-compose logs -f
  #stop containers
  $docker-compose down
  ```

  check mongo-express in port `8081`:

   Enter your username and password of mongo-express that saved in mongo-express_env

  ![mongo-express-login](https://user-images.githubusercontent.com/108535307/189728621-529d3a40-16fd-4e6f-a828-1661eaf9b000.jpg)

- **Test backend service**

  insert movie api

  POST 192.168.64.128:8080/api/movies

  ![api-insertMovie](https://user-images.githubusercontent.com/108535307/179351658-d1950e29-2930-4c0d-9ac6-ab6fbae90164.jpg)

  Show movies list

  GET 192.168.64.128:8080/api/movies

  ![api-listMovies](https://user-images.githubusercontent.com/108535307/179351677-956e47f5-efa2-4796-839f-8d66c0351b24.jpg)

  update movie

  POST 192.168.64.128:8080/api/update

  ![updateMovie](https://user-images.githubusercontent.com/108535307/179351681-44e0cc7f-b14d-493f-b2ef-8b7b69ad8ffd.jpg)

  delete movie

  POST 192.168.64.128:8080/api/delete

  ![deleteMovie](https://user-images.githubusercontent.com/108535307/179351688-b0a0f2f7-fe19-45cc-86f1-787e4ea21e4d.jpg)


