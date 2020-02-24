### Grab a list of your containers
`docker ps -a` for a list of containers

### Run bash inside your container
`docker run -it <image> /bin/bash`

## How to expose the docker to your host machine so `lein` can interact with it

#### Expose Datomic
``` 
ports:
   - "4334:4334"
   - "4335:4335"
   - "4336:4336"
```
#### Run `lein repl` from host
