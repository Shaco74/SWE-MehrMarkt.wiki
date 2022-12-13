### deploying the app on your computer

1. install <a href="https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe">Docker</a> (make sure you check "add docker to system Path variable or so")


2. install <a href="https://code.visualstudio.com/download">Visual studio Code<a/> 


3. Pull the project using Visual Studio Code from <a href="https://github.com/Shaco74/SWE-MehrMarkt.git">here<a/> (make sure you are on the branch develop-feature-docker)

4. in Visualstudio terminal, make sure you are in the main directory (that contains the docker-compose.yml file) and run:

```bash
docker compose run --build
```

The project should now be running on your localhost


If a problem occurred during steps from 1 to 4 send me a <a href="https://telegram.me/majdbousaad" target="_blank">message</a> 
