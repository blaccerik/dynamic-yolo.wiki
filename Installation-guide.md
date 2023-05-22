## Prerequisites
* Python 3.*
* Virtualenv
* Docker
* Python library: sudo apt-get install -y libpq-dev

## Updating
<details><summary>Click to expand</summary>  

If this is your first time using this app then you can skip this section. Else if there happened to be a update then there is a chance it also changed database schema. Currently the only way update it is to initialize the database again (You will lose all your data in the database).

1) bring database up
```console
sudo docker compose up -d
```
2) initialize database
```console
flask init_db
```
If this didn't work then this means the schema has changed so much that the database needs to be rebuilt

1) Shut down the database
```console
sudo docker compose down
```
2) Reset docker and volumes
```console
sudo docker system prune -a --volumes
```
3) Recreate database
```console
sudo docker compose up -d
```
4) Initialize the database:
```console
flask init_db
```
</details> 

## Running the program
<details><summary>Click to expand</summary>  

1) Open the project in your favorite IDE and go into the terminal

2) Enter the following commands:
```console
virtualenv <env_name>
```
```console
source <env_name>/bin/activate
```
```console
pip install -r requirements.txt
```
3) Next thing to do is to compose docker by entering:
```console
sudo docker compose up -d
```
4) Initialize the database:
```console
flask init_db
```
5) Run the application:
```console
waitress-serve --call project:create_app
```
6) Now the app should be running. Go to https://gitlab.cs.ttu.ee/kkuusi/dynamic-yolo/-/wikis/Usage-guide to see how to use it
</details> 

## Running in dev mode
<details><summary>Click to expand</summary>  

1) Bring up dev compose file. Only difference is that this one has pgadmin
```console
sudo docker compose -f docker-compose.dev.yml up -d
```
2) Run the server
```console
flask run
```
</details> 
