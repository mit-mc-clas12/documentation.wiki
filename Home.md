Welcome to the clas12simulations wiki!

## SQLite DB Schema
Link to the most updated SQLite DB Schema:
https://dbdiagram.io/d/5c9b829bf7c5bb70c72f6c34

## Code Testing
To test the latest version, do the following:

`mkdir -p testdir`

`cd testdir`

`git clone https://github.com/mit-mc-clas12/clas12simulations`

`cd clas12simulations`

`python src/Submit_Job.py`

This should create an sqlite database, read in an scard into a database, grab user information, grab gcards if applicable, and generate submission scripts