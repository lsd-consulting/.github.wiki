# Distributed LSD Common Deployment Types
The Distributed LSD infrastructure allows for various deployment approaches.

The one we have most experience with can be found below. 

## End-to-end testing
![lsd-e2e](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/lsd-consulting/.github/distributed/lsd-e2e.puml)

If you just want to visualise the communication within the system during end-to-end testing, this could be the solution.
Adding the distributed interceptors to the services as well as the tests, configuring them to connect directly to the database
and, optionally setting up one of the LSD plugins (lsd-cucumber or lsd-junit) in the tests (alternatively, manually complete the scenarios and reports in each test), 
is all it takes to generate sequence and component diagrams out of all captured interactions.

## Visualising system communication #1
![lsd-e2e](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/lsd-consulting/.github/distributed/lsd-ui.puml)

This approach enables continues flow capturing within a system with very easy visualisation. This setup is even simpler than the one above
as it omits the testing. It adds, however, a UI service responsible for generating the diagrams.

## Visualising system communication #2
![lsd-e2e](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/lsd-consulting/.github/distributed/lsd-ui-as-storage.puml)

A variation of the above solution is to set up the UI service as the endpoint for persisting the intercepted interactions.
One of the benefits of this approach is that the services don't need direct access to the database which simplifies the networking requirements.
The interceptors use the HTTP connector in this case and only the UI service connects to the persistent storage.

## End-to-end testing with system communication visualisation
![lsd-e2e](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/lsd-consulting/.github/distributed/lsd-e2e-ui.puml)

This deployment utilises both the testing and the continues flow visualisation. 
It's probably one that delivers most value with the least impact. 
