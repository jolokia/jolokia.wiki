## Concepts

This sections covers some idead how JMX Notifications can be transmitted to the client. The implementation should abstract away the various transports/mechanism so that can be easily exchanged and even coexist within one agent. 

### Server Push

This would be probably the most appealing solution so that the server delivers the notification as soon as it happens. Today, **WebSockets** are the way to go, but there should be a fallback mechanism a la **sock.js** for clients which can not use WebSockets directly. Whatever technology is chosen, one of the important constraints is, that any support library must be as lighweigt as possible. E.g. even Netty or Jetty as library requirement might be prohibitive. 

* [sock.js](http://sockjs.org/) is a JS browser library which supports a fallback mechanism for various push mechanism, starting with WebSockets. For this to work, the server needs to support the [sock.js protocol](https://github.com/sockjs/sockjs-protocol). Various implementations exists, but none 'standalone' Java. But maybe we can have a look how [vert.x](https://github.com/vert-x/vert.x/tree/master/vertx-core/src/main/java/org/vertx/java/core/sockjs) does it ?
* As a lighweight WebSocket library without heavy dependencies, [Java-Websockets](http://java-websocket.org/) looks quite nice.

### Push to external URL

In this scenario, the agent on the server side contacts an URL actively when a notification arrives. This URL has been provided by the client when it registers for a notification. Advantage of this solution is that there are no extra requirements for the server where the agent is deployed and that this is a real push as well. However, the flow of communication is reversed, i.e. the agent needs to initiate and issue an HTTP request, which can get quite problematic for certain firewall setups. Also, the result of the push needs to be evaluated on a server as well, so this is not something which will work with every client (e.g. the Javascript client running in a Browser. Of course, WebSockets could be an option here as well).

### Client Pull

The agent itself registers for certain notifcation on behalf of a client and queues the notifications arriving. The client then needs to query the agent itself for getting arrived notification, either directly by a request with a new type or the new notifications are added piggy pack to the respone of any request. The advantage of this solution is, that the communication direction and initiation is the same as for all other request, so no extra constraints related to the network topology are required.

Further ideas here (from [Nicholas Whitehead](https://jolokia.jira.com/browse/JOL-16)):

* **Queing Mechanism**
  * Queue identity (so we get the right notifications for each
unique listener)
  * Maximum Queued Items
  * In Memory vs. Persisted vs. In Memory overflow to Persisted
  * Cleanup queued notifications when client session is timed
out
  * Shared references (if 10 clients subscribe to the same notification, can we queue just one instance ?)
  * Queued notification conflation (if a notification of the exact same type is already in the queue, a new one overwrites it)
  * On Drop, Drop Oldest, or Newest ?  (client specified ?)
  * Quality of Service Metrics (per connected client and overall aggregate)
    - Dropped notifications  (`JMXConnectionNotification->jmx.remote.connection.notifs.lost`)
    - Conflated notifications
    - Number of notifications currently queued
* **Delivery**
  * In the form of `javax.management.remote.NotificationResult`
  * Maximum number of notifications to deliver on one response ?
    - Direct Request
      - No maximum (retrieval call can specify max number to retrieve)
    - Piggybacked
      - Optional client specified configuration parameter can determine max number of notifications to piggyback. Otherwise use default value.
  * Packaging of Piggybacked Notifications
    - Extend JSON document containing responses
    - Add notifications to response headers

## API

I see two possible options for how Jolokia can support notifications on the API level:

### Protocol Extension

The Jolokia protocol can be extended by new operatin types:

* `addnotif` - register new notifications
* `rmnotif` - remove notification
* `listnotif` - list notification

This could be slimmed down to add only a single new type `notif` with *subcommands* `add`, `rm`, `list` given in some other part of the request along with the configuration parameters for a specific notification backend (pull, ws, sockjs, push).

* **Pros**
  - Tighter backed into the agent.
  - Protocol might look simpler.
  - Direct access to the set of available MBeanServer.
  - Integration in the current commad-handler abstraction. 

* **Cons**
  - Extension of the protocol required.
  - Stronger coupling of notification mechanism with the rest.

### MBean `NotificationHandler`

Notification handling could also be done only via a dedicated MBean without any extenion of the Jolokia protocol. An interface of this MBean could look like:

```java
public interface NotificationHandlerMBean {

    /**
     * Add a new notification listener for a given client and MBean
     * @param client client id identifying the current client. This id must be 
     *               generated on the client side, butshould be hidden away by 
     *               a client library. Needed for associating all listeners 
     *               with a certain client. 
     *               Maybe security should be added here too ?
     * @param mbean the MBean on which to register the listener
     * @param type specifying the notification backend/model. Something like 
                     "pull", "sockjs", "ws" or "push"
     * @param config configuration specific for the backend but also including 
     *               common options like filters or handback objects.
     * @return a unique handler id used for removing the listener later on
     */
    public String addListener(String client, ObjectName mbean, 
                              String type, JSONObject config);

    /**
     * Remove a notification listener
     * @param client client id (see above)
     * @param handle handle created during addListener()
     */
    public void rmListener(String client, String handle);

    /**
     * Update freshness of this client. Since we use a stateless model, the server 
     * needs to know somehow, when a client fades away without unregistering all its 
     * listeners. The idea is, that a client has to send a ping within certain 
     * intervals and if this ping is missing, the client is considered as stale and 
     * all its listeners get removed automatically then.
     *
     * @param client client id (see above)
     */
    public void ping(String client);

    /**
     * List all listener registered by a client along with its configuration 
     * parameters
     *
     * @param client client id (see above)
     * @return a JSON object describing all listeners. Keys are probably the handles 
     *         created during addListener(). Values are the configuration of the 
     *         listener jobs.
     */
    public JSONObject list(String client);
}
```

* **Pros**
  - Loose coupling, can be switched off by simply not installing this MBeans
  - Can be used with the current protocol (simply by using `EXEC` requests.)
  
* **Cons**
  - Requests (especially GET requests) might look ugly, because of the JSON parameters. 
  - No direct access to the set of available MBeanServers
  - Singleton which might have problems with multiple deployed agents (which can happen, 
    if Jolokia is included in various places).

## Comments

*Feel free to add your comments here, maybe with a backlink to yourself*


