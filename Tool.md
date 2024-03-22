## Multi-perspective MRS event log analysis

### Load data
* Load the multi-robot [event log](https://github.com/SaraPettinari/ekg_multi_query/blob/dev-2.0/docs/data/running-mrs.csv)

* Select the following information:

![image](https://github.com/SaraPettinari/ekg_multi_query/assets/26749593/cb0e2be8-7a88-455e-ad9a-f9201e302edb)

  * _lifecycle_ is required for continuous perspectives analysis (spatial movement over time)
  * _msg_id_ and _msg_role_ are required for communication analysis
  * Selecting _msg_id_ also as an entity, enables the creation of communication directly-follows relations
  * _x_, _y_ and _z_ parameters are required for spatial analysis
  * Selecting _robot_ as an entity, enables the creation of directly-follows relations only between events related to the same robot

### Aggregate nodes
Data loading creates as many Event nodes as the event log records, plus Entity nodes are created for unique values of _msg_id_ and _robot_ entity types. Event nodes can be aggregated using the EKG-discovery interface:

![image](https://github.com/SaraPettinari/ekg_multi_query/assets/26749593/aadf395d-01b0-4549-9380-b8fa38789e92)

This selection creates Class nodes only if events share the same _activity_ name and are correlated to the same entity of _robot_ type. Whereas, the aggregation for different _msg_id_ is not considered.

The aggregation result is as follows:

![image](https://github.com/SaraPettinari/ekg_multi_query/assets/26749593/92408e09-2ef2-43f2-8994-63b07bff5cdf)

The graph can be manipulated via:
  * _Edge visibility_ enables hiding an edge of a specific type
  * _Toggle direction_ enables rotating the graph

### Enhancement interface
The _Enhancement GUI_ button uploads the visualization of the aggregated EKG and the multiple perspectives:

![image](https://github.com/SaraPettinari/ekg_multi_query/assets/26749593/1751f6cd-e2b8-486d-9eff-87a08119a2c8)

