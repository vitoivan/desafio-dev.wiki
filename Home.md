# ByCoders Desafio Dev - Project Documentation

## Sumary
- [Details](#Details)
- [Tests](#Tests)
- [MakeFile in Root Folder](#Makefile-in-root)
- [MakeFile in tests Folder](#Makefile-in-automated-tests)

### Details
- Ports that the program uses:  
`5432 - postgres`  
`3000 - api`  
`3001 - Frontend`  

### Tests
- **For the unit tests you need**:  
&nbsp;1. make sure that your terminal its in the `api folder`  
&nbsp;2. activate the virtual environment running `source .venv/bin/activate`  
&nbsp;3. then run `pytest`  

- **For automated tests you need**:  
&nbsp;1. Download your browser driver [Chrome](https://chromedriver.chromium.org/downloads) or [Firefox](https://github.com/mozilla/geckodriver)  
&nbsp;2. Put the file of this driver your python installation folder  
&nbsp;3. make sure that your terminal its in the `automated_tests folder`  
&nbsp;4. run `make`  
&nbsp;5. activate the new virtual environment running `source .venv/bin/activate`  
&nbsp;6. then run `make tests`  


### Makefile in root

- This Makefile is to easily start, setup and stop the project environment

- ### Commands  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make start-docker` - Command used to start the dockers-containers  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make stop-docker` - Command used to stop the dockers-containers  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make start-front` - Command used to start the front-end (react app)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make setup-front` - Command used to download the front-end (react app) dependencies  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make start-back` - Command used to download the api dependencies  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make active-postgres` - Command used to active the postgress process on port 5432  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make disable-postgres` - Command used to desactive the postgress process on port 5432   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make start-servers` - start-docker + start-front    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make stop` - stop-docker + active-postgres    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make start` - setup-back + setup-front + start-servers  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make` - disable-postgres + start  


   
### Makefile in automated tests

- This Makefile is to easily start and stop the automated tests

- ### Commands  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make` - setup  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make clean` - Command used to delete the .venv folder   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make setup` - Command used to create the .venv folder  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - `make test` - Comand used to run the automated tests  
