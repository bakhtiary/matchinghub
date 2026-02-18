# Who this is for
This is for Backend, ML and data engineers who need to implement and evolve a search service and
without requiring the engineer to be a search engine expert.


# What problem they have today
A lot of work needs to be done just to create the infra that can provide even a baseline retrieval and ranking algorithm and
then keep track of the quality of the search. Afterward, if the engineers need to iterate over the algorithm 
extra work needs to be done to create datasets, build models and finally route between different models slowly.

So even though bringing up a one of search service stack is easy, 
* relevance quality is hard to measure
* changes are risky and rarely tested
* feedback data is collected inconsistently
* experimentation requires custom glue code
* regressions are often discovered too late

# What v1 solves
It creates an out of the box solution that serves a search algorithm for a job search application. It provides out 
of the box monitoring and data acquisition. It provides capability to run different algorithms and compare them. 
At the same time it provides endpoints for creating and serving datasets. 

# What v1 explicitly does not solve

* No fancy frontend,
* No resume parsing or candidate matching
* No integration with different HR system
* No complex personalization
* No automated model training

# What a team can do after 30 days working with this system

* measure and detect quality of search results.
* run an experiment comparing 2 or more algorithms
* generate a rolling training and testing dataset

# Example search flow 
 
1. One endpoint is used to configure an algorithm (X) for serving. The algorithm can be 
chosen from a fixed list of retrieval and ranking strategies and configured accordingly.
2. An endpoint to ingest batch jobs is used to fill the database of the algorithm with job data. 
3. From there on the same endpoint can be used to append new datapoints to the incoming datapoint.
4. Another endpoint serves search results based on users requests and user specifications. The response
will contain a search ID along with the results.
5. Results of served results is recorded using another endpoint and the ID. (clicks, applies)

# Observability

opentelemetry-instrumentation will be used to send data to ingestion points configured by envvars.
The reported information will include:
* corpus size
* ranking scores
* chosen strategy
* search queries latency

# dataset snapshots

1. Dataset snapshots can be configured and created via rest endpoints.
2. These snapshots can be used with another rest endpoint to retrieve datasamples.

# Bring Your Own Algorithm

1. An external algorithm can be added by calling an endpoint and specifying a new endpoint as a new algorithm
2. Traffic between the different algorithms will be controlled using another endpoint that sets ratios



