
1) Why Docker Compose?
	So far, we have single containers. But real applications often need multiple containers working together:
	- Web server + database
	- API + cache + worker
	- Frontend + backend + message queue
	Managing these with individual docker run commands gets painful:
	```
	#Without Compose - messy and error-prone
	docker network create myapp
	docker volume create mydata
	docker run -d --name db --network myapp -v mydata:/var/lib/postgresql/data postgres:16
	docker run -d --name api --network myapp -e DATABASE_URL=postgres://db/app myapi:1.0.0
	docker run -d --name web --network myapp -p 80:80 nginx:1.28
	```
	Docker Compose lets you define everything in one file:
	```
	services:
	  db:
		image: postgres:16
		volumes:
		  - mydata:/var/lib/postgressql/data
	  api:
		image: myapi:1.0.0
		environment:
		  - DATABASE_URL:postgres://db/app
	  web:
	    image: nginx:1.28
	    ports:
	      - "80:80"
	volumes:
	  mydata:	    
	```
2) Project Setup
		Create a project directory:
			```mkdir joke-dashboard && cd joke-dashboard```
		We will create three files:
			```joke-dashboard/
			|-- docker-compose.yaml
			|-- Dockerfile.updater
			|-- updater```
3) The Updater Script
	Create updater:
	```
	#!/bin/bash
	# Fetch dad jokes and update the HTML page
	
	API_URL="https://icanhazdadjoke.com/"
	HTML_FILE="/html/index.html"
	
	echo "Starting joke updater..."
	
	while true; do
	  # Fetch a random dad joke
	  JOKE=$(curl -s "$API_URL" -H "Accept: text/plain")
	
	  # Generate HTML
	  cat > "$HTML_FILE" << EOF
	<!DOCTYPE html>
	<html>
	<head>
	  <title>Dad Joke Dashboard</title>
	  <style>
	    body {
	      font-family: sans-serif;
	      max-width: 600px;
	      margin: 50px auto;
	      padding: 20px;
	      text-align: center;
	    }
	    .joke {
	      font-size: 1.5em;
	      margin: 40px 0;
	      padding: 20px;
	      background: #f0f0f0;
	      border-radius: 10px;
	    }
	    .meta {
	      color: #666;
	      font-size: 0.9em;
	    }
	  </style>
	</head>
	<body>
	  <h1>Dad Joke Dashboard</h1>
	  <div class="joke">$JOKE</div>
	  <p class="meta">Updated: $(date)</p>
	  <p class="meta">Refreshes every 30 seconds</p>
	</body>
	</html>
	EOF
	
	  echo "Updated joke: $JOKE"
	  sleep 30
	done
```
4) The Updater Dockerfile
   Create Dockerfile.updater:
```
FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y --no-install-recommends curl ca-certificates && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY updater .
RUN chmod +x updater

CMD ["./updater"]
```
5) Docker Compose File
   Create docker-compose.yaml:
   ```
services:
  updater:
    build:
      context: .
      dockerfile: Dockerfile.updater
    volumes:
      - html:/html
    restart: unless-stopped

  web:
    image: nginx:1.28
    ports:
      - "8080:80"
    volumes:
      - html:/usr/share/nginx/html:ro
    restart: unless-stopped

volumes:
  html:
```

6) Run It
   ```
# Start both containers
docker compose up -d

# View logs
docker compose logs -f

# Check running containers
docker compose ps
```
