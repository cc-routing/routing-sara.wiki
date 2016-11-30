# Brief intro
* SARA is a versatile, efficient and extendable map-routing algorithm
* It requires data preprocessing in order to work properly
    * One-time network preprocessing (see [partitioning](https://github.com/blahami2/routing-sara/wiki/Partitioning))
        * Creates hierarchical structure of the network data
        * Complex operation (time-consuming)
    * Repeatable customization (see [customization](https://github.com/blahami2/routing-sara/wiki/Customization))
        * Precomputes data for a concrete metric
        * Much faster than partitioning
* Algorithm then works on the preprocessed data and efficiently searches for route
    * See [query](https://github.com/blahami2/routing-sara/wiki/Query)

# Features
* Map-routing
* Handling turn-restrictions via turn-tables (see [description](https://github.com/blahami2/routing/wiki/Algorithms#turn-restriction-representations))
* Multiple metrics (length, time, ...)
* Routing over multiple regions (states)

# Possible extensions and improvements
* Persistent-memory based model (currently RAM-based)
* Efficiency improvement
* Memory-consumption improvement
* Tours
* Etc.