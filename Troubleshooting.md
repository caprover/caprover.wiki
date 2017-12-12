### Cannot connect <ip_server>:3000?
There is a whole set of reasons for this.

First you need to make sure that CaptainDuckDuck is running on your server. To check this, ssh to your server and run `docker service ps captain-captain --no-trunc`. You might see Captain is getting restarted constantly due to an error. Fix the issue and retry. See here for example: https://github.com/githubsaturn/captainduckduck/issues/14

Linode for example is notorious for [this kind of problem](https://github.com/docker/machine/issues/2753#issuecomment-171822791) and [this](https://github.com/docker/machine/issues/2753#issuecomment-188353704)

If you don't see any errors when your ran `docker service ps captain-captain --no-trunc`, then try `curl localhost:3000 -v`. If successful, it's probably your firewall that's blocking the connection. See firewall section in wiki.

### How to stop and remove Captain?
Captain uses docker swarm to support clustering and restarting containers if they stop. That's why it keeps re-appearing. Try this:

`docker service rm $(docker service ls -q)`

then

`docker swarm leave --force`
