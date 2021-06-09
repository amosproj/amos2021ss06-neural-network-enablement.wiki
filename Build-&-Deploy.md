### Requirements

The software runs on an Atlas 200DK board, which has `Python 3.7.5` and the `pyACL` library installed.

To verify, that `pyACL` is available, one can run the script `Webservice/scripts/check_acl_libary.sh`.

The python version is checked in the setup step (below). 

<br />

### Setup
The script `Webservice/scripts/setup.sh` sets up a the environment initially.

If the environment is set up already, it updates the dependencies. 

### Build
There is no explicit build step. It can be run directly after a successful setup.

### Test
To execute the tests, one can run the script `Webservice/scripts/test.sh`.

<br />

### Run
The script `Webservice/script/run.sh` starts the webservice and prints the URL. One can open it in the browser and start using the software.