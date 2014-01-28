During the initial beta releases of ServiceInsight, the application included a featured nicknamed "Queue Explorer" which provided MSMQ management features (e.g. CRUD on Queues and messages).

This feature has been removed from ServiceInsight (starting with Beta refresh 5).

#### Why ? 

ServiceInsight is focused on advanced visualization and debugging assistance for NServiceBus, across all support transports (and not only MSMQ).

Most transports supported by NServiceBus have good management tools OOTB (e.g. RabbitMQ or SQL Server) and other lack (as of the writing of this page) effective tooling support OOTB (MSMQ being the best example).

While there is a gap in the OOTB offering of such a management tool for MSMQ, there are several tools offered by 3rd party software vendors that can do the job, including:

* **Daniel Halan's [NServiceBus Queue Manager](http://blog.halan.se/post/Service-Bus-MQ-Manager-v400-Released.aspx)** - A freely downloadable tool developed by Daniel Halan, aimed specifically at NServiceBus features for working with MSMQ.
* **Cogin's [QueueExplorer](http://www.cogin.com/mq/)** - An Explorer-like MSMQ management commercially available tool.

We recommend that you evaluate both these tools and find the right match for your MSMQ management needs (we actually use them internally, in [Particular Software](http://particular.net)).

After significant feedback and analysis of user feedback, We have reached the conclusion that developing another MSMQ management will not provide any additional value, and will only distract ServiceInsight from fulfilling its end goals of making distributed applications easy to grok, visualize and debug. 

#### Next steps for MSMQ Management with NServiceBus

As described above, we highly recommend you examine any of the existing 3rd party tools for MSMQ management. 

If you have already purchased a ServiceInsight license (as part of the beta early-bird offering) we would like to offer you a free license for Cogin's Queue Explorer. Please [contact us](http://particular.net/contactus) (if we have not already contacted you and proactively offered it to you).

As a limited-time offering, we will also be adding a Cogin Queue Explorer license to customers of the [Particular Software platform](http://particular.net/service-platform). Please Please [contact us](http://particular.net/contactus) for details on this offering.

#### Feedback and comments

We would very much like to know of any comments and feedback you may have. 

We did not take this decision lightly, and we would like to know if you have any concerns or suggestions regarding it, or any other topic. 

* [Contact us](http://particular.net/contactus).
* [Discussion group](https://groups.google.com/forum/#!forum/particularsoftware)


Best Regards,
Danny Cohen
Director of Product Development
Particular Software
