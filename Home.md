# Welcome to the Rosetta wiki!

Rosetta is a research project for machine learning applications in the cybersecurity field. The main interface to the project is a GraphQL API service with query capabilities to automate the following:

* Fake log messages in different formats.
* Convert one log format into another.
* Train and test machine learning models on your own log data.
* Test pre-trained models.
* Send fake log messages to different destinations in multiple formats. 

# Rosetta Installation

- Clone the repository.
- Install the required packages using `pip install -r requirements.txt`. 
- Change directory to backend directory using `cd backend`. 
- Start the server using `uvicorn backend.app.main:app --host 0.0.0.0 --port 8000 --reload`.

# Run Rosetta in a Container

- Build the docker image using `docker build -t rosetta .`.
- Run a container of the image using `docker run -p 8000:8000 rosetta`.
- [Optional] You can run a container of a ready image using `docker run -p 8000:8000 aymanam/rosetta:latest`.

# Connecting to Resetta

* **GraphiQL Explorer**: You can use the built-in GraphiQL in-browser tool `http://[rosseta-address]:[port]` for writing, validating, and
testing your GraphQL queries. Type queries into left side of the screen, and you will see intelligent typeaheads aware of the current GraphQL type schema and live syntax and  validation errors highlighted within the text. You can also click on the Explorer page to view a list of the available queries.

* **API Client**: You can use your favorite API client to connect to the API, I have added a postman collection to the project for your reference.

