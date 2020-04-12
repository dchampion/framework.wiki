# Features
## Long-Running Operation With Polling
The <i>callback</i> is a well-known pattern for handling long-running operations in self-contained software systems. One component of the system issues a request to another. Some time later, on completion of the request, the component that received the request <i>calls back</i> the component that made the request to hand over the results. In the meantime the requester is free to carry on performing other tasks, without putting the entire system on hold while it awaits the results of the long-running operation.

This pattern can work well in distributed systems, too&mdash;say in a microservices environment where little or no distinction is made between components making requests (<i>clients</i>) and those receiving and fulfilling them (<i>servers</i>).

But what about the internet, where a web client (browser, e.g.) makes a request for a long-running operation to a server <i>n</i> hops away on the other side of the globe? The request part is easy; the callback not so much.

For this type of interaction we need a different approach; one that is implemented in this framework, and to which I refer as the <i>order-for-pickup</i> pattern (whereas the traditional callback might be referred to as <i>order-for-delivery</i> pattern).

This framework implements a simplified version of the <i>Long Running Operation with Polling</i> pattern <a href=http://restalk-patterns.org/long-running-operation-polling.html target="_blank">described in this blog post</a>. Some known use cases of this pattern are the <i><a href=https://docs.aws.amazon.com/amazonglacier/latest/dev/job-operations.html target="_blank">AWS Glacier REST API</a></i> and the <i><a href=https://docs.microsoft.com/en-us/azure/virtual-machines/linux/create-vm-rest-api target="_blank">Microsoft Azure REST API for Virtual Machines</a></i>.

For documentation on the specific implementation details of this framework, you can build and inspect the Javadocs for this project (see the section <i>Build the Java Tools Framework and Demo Project</i> in <a href=https://github.com/dchampion/framework target="_blank">this project's README</a> for more information).