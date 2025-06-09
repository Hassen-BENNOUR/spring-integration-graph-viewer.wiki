# Welcome to the spring-integration-graph-viewer wiki!


## How to visualize a Spring Integration graph ?
### Building a bridge from enterprise Java to graph

Spring Integration framework is able to represent the current state of all EIP components and their relations in the
form of a JSON graph. It seems useful for learning and debugging but unfortunately none of the googleable tools (which
are just 1st and 2nd) gives enough flexibility for visualization and analysis of such a graph. In this article I’ll show
you how to address this problem by importing the graph into the D3 graph where such abilities are the first
class citizens.

TL;DR (for the impatient)
Short story long, all you need to do is:

Provide the graph output in JSON format from a known URL;
Hope this would be enough. If not, welcome the rest of the article.

The following content supposes you are familiar with the Spring ecosystem and have a basic notion of the D3 graph. 
But if there’s no such notion, it’s OK – there are links to the explaining
resources along the text.
Obtaining the graph as JSON
There are 2 complementary ways to get the graph from a running application:

If using the spring-integration-http (or spring-integration-webflux) module, then the graph can be obtained from the
Integration Graph Controller.
If using spring-integration-core together with Spring Boot Actuator, then the graph can be obtained from the Actuator’s
integrationgraph endpoint (which is not available from the web by default).
In both cases the response should look like:

<code>
{
"contentDescriptor": {
"providerVersion": "6.3.1",
"providerFormatVersion": 1.2,
"provider": "spring-integration",
"name": "clean-architecture-template"
},
"nodes": [
    {
    "nodeId": 1,
    "componentType": "channel",
    "integrationPatternType": "executor_channel",
    "integrationPatternCategory": "messaging_channel",
    "properties": {      },
      "sendTimers": {
        "successes": {
          "count": 0,
          "mean": 0,
          "max": 0
        },
        "failures": {
          "count": 0,
          "mean": 0,
          "max": 0
        }
      },
      "name": "AMQP_OUTBOUND_CHANNEL_ADAPTER_INPUT_CHANNEL",
      "observed": false
    },
// ...
],
"links": [
{
"from": 22,
"to": 1,
"type": "output"
},
// ...
]
}
</code>


There are always 3 fields on the top level: a single object named contentDescriptor and two arrays named nodes and links
for vertices and edges accordingly. The idea behind this representation is quite straightforward: from and to fields of
each element in the links array refer to the nodeId field of certain elements in the nodes array. The graph’s model is
described in detail in the corresponding chapter of Spring Integration documentation.

Note that channels (in terms of EIP) are not edges in the graph. Instead, they are just vertices much like adapters,
filters, etc, though their componentType values usually end with “channel” suffix.

Hereinafter, we’ll use terms “vertices” and “nodes” as well as “edges” and “links” interchangeably to make a closer
reference to the domain. No semantic difference is hidden here.
Just in case
Before fetching the graph right from remote service, I’d recommend you to do it from something simpler, say, from your
web browser by means of navigating to http://localhost:8080/actuator/integrationgraph (in case of Spring Boot Actuator).
If the response is not similar to the JSON shown above, then there’s no sense to proceed, we must fix the problem right
here.

Usually the reason is either CORS restrictions or unavailability of the graph producing component. If you have a locally
deployed application on Spring Boot Actuator, then both issues can be eliminated by adding the following lines into the
application configuration:

<code>
management:
  endpoints:
    web:
      exposure:
        include: '*'
      cors:
        allowed-origins: '*'
        allowed-methods: '*'
</code>

And if your application uses pure Spring Integration,
see [this page](https://docs.spring.io/spring-integration/docs/5.2.5.RELEASE/reference/html/system-management.html#integration-graph-controller)
of the documentation.
