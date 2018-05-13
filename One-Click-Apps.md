## One-Click Apps
CaptainDuckDuck has built-in support for several popular apps that can be deployed as is. These include WordPress, MySQL, MongoDB and etc.

![OneClickAppsCaptainDuckDuck](https://i.imgur.com/Tlgbkmy.png)


They all come with pre-configured settings, however, you'll be have the option to customize the settings. For example, MySQL database uses port 3306, but you can change this port to another port if it suits your needs. Note that since all these applications are Docker containers, you can have multiple MySQL databases on running on port 3306 without having any conflict. 

However, if you want to connect to your database from a remote machine (e.g. your laptop) you need to map a container port to a server port. In that case, you have to map two different ports on the server, for example:
- Port 1001 of the server goes to mysql-1 port 3306
- Port 1002 of the server goes to mysql-2 port 3306

Port mapping is needed if you want to connect to a database from a remote machine. You can read more about it [here](https://github.com/githubsaturn/captainduckduck/wiki/App-Configuration#port-mapping).