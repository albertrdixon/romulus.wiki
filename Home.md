Romulus is a kubernetes ingress controller that supports different loadbalancers and proxies. Routes to resources in your cluster are configured with Ingresses and Service annotations. Romulus will prefer to connect Frontends to Endpoints, but will fall back to Service ClusterIP or ExternalIPs.

###### Supported Backends

* [Vulcan Proxy](http://vulcand.github.io)
* [Traefik Proxy](http://traefik.github.io)

###### How to Customize

* [With Annotations](./Annotations)

###### Examples

* [Examples](../tree/master/examples)
