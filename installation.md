**Requirements:** Webserver with php and pdo extension, RDM database.

Easiest way to install the tools is to "git clone https://github.com/PickleRickVE/RealDeviceMap-tools" on your webserver. In config directory copy config.example.php to config.php and fill-in your credentials for RDM database. An own tileserver is optional.

## Docker: 
If you have difficulties connecting to your database, safest way is to use docker.

1. Clone the repo wherever you want on your server and cd into the new folder. 
2. Do "docker build -t rdmtools ." to build a local docker image. 
3. Add the following to your docker-compose.yml where your database is included:
  
```
  tools:
    image: rdmtools:latest
    container_name: rdmtools
    depends_on:
      - db
    volumes:
      - ./tools_config:/var/www/html/config/
      - /etc/localtime:/etc/localtime:ro
    ports:
      - 9006:80
```

4. Create directory "tools_config" and put your config.php into it. Fill in "db" for DB_HOST.

After starting docker you'll reach your tools at http://your-server:9006. For **updates** simply git pull and repeat step 2.