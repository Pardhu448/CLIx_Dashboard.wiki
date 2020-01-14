In this part of the wiki, we will give detailed steps involved in setting up CLIx_dashboard on a server or on a local machine. 

##### Get Source Code
0. create a folder for CLIxDashboard - 'mkdir CLIxDashboard' and move into it
1. 'git clone' following repos - [CLIxDashboard](https://github.com/Pardhu448/CLIxDashboard), [clix_dashboard_backend](https://github.com/Pardhu448/clix_dashboard_backend), [clix_dashboard_ui](https://github.com/Pardhu448/clix_dashboard_ui)

##### Update machine specific variables
2. check which ports are available for postgres using this command - sudo lsof -i -P -n | grep LISTEN
3. Following are usual ports used for potgresql - 5432, 5433, 5434. Use whichever is available at two places:
   - <Available POSTGRES PORT> in docker-compose.yml file of CLIxDashboard
   - <Available POSTGRES PORT> in [config.py](https://github.com/Pardhu448/clix_dashboard_backend/blob/master/config.py) file of clix_dashboard_backend
4. Now update local machine/server ip address <server ip address> in docker-compose.yml file of CLIxDashboard
5. Update POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD in docker-compose.yml file of CLIxDashboard
6. Get uid of user in host machine where the above mentioned folders are present. Then update 'DOCKER_UID' in with this uid in docker-compose.yml file of CLIxDashboard

##### Setup clix_dashboard_backend 
7. Follow the steps described [here](https://github.com/Pardhu448/clix_dashboard_backend/wiki/Setup-clix_dashboard_backend) to setup CLIx_dashboard backend
 
##### orchestrate constituent containers
8. run 'docker-compose up -d' command in the CLIx_dashboard directory

9. Open CLIx_dashboard website at port 3000  