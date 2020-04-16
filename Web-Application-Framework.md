# Summary
The features of this web application framework are summarized at a high level in the sections that follow.

For documentation on the implementation details of these features, build and inspect the Javadocs for the <i>framework</i> and its companion <i>framework-demo</i> repository (see the section <a href=https://github.com/dchampion/framework#build-the-framework-and-framework-demo-projects target="_blank"><i>Build the framework and framework-demo Projects</i></a> in the <i>framework</i> README for more information).

# Features
## Long-Running Operation With Polling
The <i>callback</i> is a well-known pattern for handling long-running operations in self-contained software systems. One component of the system issues a request to another. Some time later, on completion of the request, the component that received the request <i>calls back</i> the component that made the request to hand over the results. In the meantime the requester is free to carry on performing other tasks without putting the entire system on hold while it awaits the results of the long-running operation.

This pattern can work well in distributed systems, too&mdash;say in a microservices environment where little or no distinction is made between components making requests (<i>clients</i>) and those receiving and fulfilling them (<i>servers</i>).

But what about the internet, where a web client (e.g. a web browser) makes a request for a long-running operation to a server several hops away on the other side of the globe? The request part is easy; the callback not so much.

For this type of interaction we need a different approach; one that is implemented in this framework, and to which I refer as the <i>order-for-pickup</i> pattern (whereas the traditional callback might be referred to as <i>order-for-delivery</i> pattern).

This framework implements a simplified version of the <i>Long Running Operation with Polling</i> pattern <a href=http://restalk-patterns.org/long-running-operation-polling.html target="_blank">described in this blog post</a>. Some known use cases of this pattern are the <i><a href=https://docs.aws.amazon.com/amazonglacier/latest/dev/job-operations.html target="_blank">AWS Glacier REST API</a></i> and the <i><a href=https://docs.microsoft.com/en-us/azure/virtual-machines/linux/create-vm-rest-api target="_blank">Microsoft Azure REST API for Virtual Machines</a></i>.

## Identity Management
Identity management concerns the authentication of <i>subjects</i> (typically humans, but also other systems) as a precondition of access to secure digital assets like email or bank accounts. Such systems aim to ensure the subject is who he/she/it claims to be prior to granting access to the secured assets he/she/it claims to possess.

 Some super-secure systems manage identity based on something you <i>have</i> (e.g. a physical key or a dongle), and fewer still to something you <i>are</i> (e.g. a fingerprint or the pattern of blood vessels in your retina).
 
 But the vast majority of systems today rely on something you <i>know</i>; specifically the combination of a unique identifier and a secret key (commonly known as <i>usernames</i> and <i>passwords</i>). This is unfortunate, because we humans are notoriously bad at keeping secrets; either the secrets are too predictable, too visible, or both. Aware of this reality, bad actors deploy a fearsome arsenal of resources to exploit it, which should cause anyone to think carefully when choosing a password to secure an online bank account.
 
 Humans are hardly to blame for this state of affairs. All too often systems put an undue burden on us to invent <i>good</i> secrets (think of password strength requirements like minimum-length and/or the use of special characters), much less remember them. The problem is exacerbated by the vast number of identity management systems with which we interact. As a result, we find clever ways to satisfy the bare minimum requirements of the identity management system which, perversely, yield worse passwords than the requirements were intended to prevent (<i>P@55w0rd1!</i> anyone?).

 The identity management system demonstrated in this framework addresses many of these problems in a practical and elegant way. Rather than imposing self-defeating length or complexity requirements on users when registering an identity (the sole exception being that the secret must be at least 8 characters in length), it determines whether the proposed secret has ever been leaked in a publicly-disclosed data breach, and rejects the secret if it has. Further, once an identity has been registered, each time it is used subsequently to authenticate a user it is rechecked, and if the secret is discovered to have appeared in a data breach that occurred <i>since</i> a previous  registration or authentication, the user is prompted to change it.

 This approach effectively prevents the selection of a poor secret, and does so without imposing arbitrary minimum-length or complexity requirements on the user (a <i>poor</i> secret by this definition means one that is easily crackable by a cyber criminal).

 To see a bite-sized implementation of this approach, and a fuller explanation of its details, see a proof-of-concept (written in <i>Python</i>) in <a href=https://github.com/dchampion/check-pass _target="blank">this repository</a>.
 
 For a deeper dive on the valuable contributions to the areas of password quality and security leveraged by this framework by the likes of Troy Hunt, the Open Web Application Security Project (OWASP), the National Institute of Standards and Technology (NIST), and others, consult these excellent links:

 * <a href=https://www.troyhunt.com/passwords-evolved-authentication-guidance-for-the-modern-era _target="blank">Passwords Evolved: Authentication Guidance for the Modern Era</a>
 * <a href=https://www.troyhunt.com/introducing-306-million-freely-downloadable-pwned-passwords _target="blank">Introducing 306 Million Freely Downloadable Pwned Passwords</a>
 * <a href=https://pages.nist.gov/800-63-3/sp800-63-3.html _target="blank">NIST Digital Identity Guidelines</a>
 * <a href=https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html _target="blank">OWASP password storage cheat-sheet</a>