# Who this is for
This is for Backend, ML and data engineers who need to implement the infra for a search service that people can use to
find suitable jobs.


# What problem they have today
A lot of work needs to be done just to create the infra that can provide even a baseline algorithm and
then keep track of the quality of the search. Afterward, if the engineers need to iterate over the algorithm 
extra work needs to be done to create datasets, build models and finally route between different models slowly.

# What v1 solves
It creates an out of the box solution that serves a search algorithm for a job search application. It provides out 
of the box monitoring and data acquisition. It provides capability to run different algorithms and compare them. 
At the same time it provides endpoints for creating and serving datasets. 

# What v1 explicitly does not solve

No fancy frontend ... for now :D. 

# Example search flow 
 
1. One endpoint is used to initialize an algorithm (X) for serving. The algorithm can be chosen from a fixed list of options baked into the program.
2. An endpoint to ingest batch jobs is used to fill the database of the algorithm with job data. 
3. From there on the same endpoint can be used to append new datapoints to the incoming datapoint.
4. Another endpoint serves search results based on users requests and user specifications. The response
will contain a search ID along with the results.
5. Results of served results is recorded using another endpoint and the ID. (clicks, applies)

# Observability

opentelemetry-instrumentation will be used to send data to ingestion points configured by envvars

# dataset creation

1. An endpoint triggers a dataset creation job. This will provide the id of a new dataset and snapshot it.
2. The ID can be used with another rest endpoint to get the individual members of the dataset.

# Bring Your Own Algorithm

1. An external algorithm can be added by calling an endpoint and specifying a new endpoint as a new algorithm
2. Traffic between the different algorithms will be controlled using another endpoint that sets ratios





