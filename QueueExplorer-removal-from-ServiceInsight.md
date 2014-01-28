During the initial beta releases of ServiceInsight, the application included a featured nicknamed "Queue Explorer" which provided MSMQ management features (e.g. CRUD on Queues and messages).

This feature has been removed from ServiceInsight (starting with Beta refresh 5).

#### Why ? 

ServiceInsight is focused on advanced visualization and debugging assistance for NServiceBus, across all support transports (and not only MSMQ).

Most transports supported by NServiceBus have good management tools OOTB (e.g. RabbitMQ or SQL Server) and other lack (as of the writing of this page) effective tooling support OOTB (MSMQ being the best example).

While there is a gap in the OOTB offering of such a management tool for MSMQ, there are several tools offered by 3rd party software vendors that can do the job, including:

* **Daniel Halan's [NServiceBus Queue Manager](http://blog.halan.se/post/Service-Bus-MQ-Manager-v400-Released.aspx)** - A freely downloadable tool developed by Daniel Halan, aimed specifically at NServiceBus features for working with MSMQ.
* **[Cogin QueueExplorer](http://www.cogin.com/mq/)** - An Explorer-like MSMQ management tool.

We recommend that you evaluate both these tools and find the right match for your MSMQ management needs (we actually use them internally, in [Particular Software](http://particular.net)).


