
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
	
	```