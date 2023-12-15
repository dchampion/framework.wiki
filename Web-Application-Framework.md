# Summary
The features of this web application framework are summarized at a high level in the sections that follow.

For documentation on the implementation details of this framework, and/or a small web application that demonstrates its features, build and read the respective Javadocs (see the section <a href=https://github.com/dchampion/framework#build-the-framework-and-framework-demo-projects target="_blank"><i>Build the framework and framework-demo Projects</i></a> in the <i>framework</i> README to learn how to do this).

This application framework is a work in progress. Please feel free to download, build, run, debug, and/or tinker with the code yourself. I invite you to tell me why you think it sucks. All I ask in return is that you tell me how you would do it better.

# Features
## Long-Running Operation With Polling
The <i>callback</i> is a well-known pattern for handling long-running operations in self-contained software systems. One component of the system issues a request to another. Some time later, on completion of the request, the component that received the request <i>calls back</i> the component that made the request to hand over the results. In the meantime the requesting component is free to carry on performing other tasks without putting the entire system on hold while it awaits the results of the long-running operation.

This pattern can work well in distributed systems, too&mdash;say in a microservices environment where little or no distinction is made between components making requests (<i>clients</i>) and those receiving and fulfilling them (<i>servers</i>).

But what about the internet, where a web client (e.g. a web browser) makes a request for a long-running operation to a server several hops away on the other side of the globe? The request part is easy; the callback not so much.

For this type of interaction we need a different approach; one that is implemented in this framework, and to which I refer as the <i>order-for-pickup</i> pattern (whereas the traditional callback might be referred to as the <i>order-for-delivery</i> pattern).

This framework implements a simplified version of the <i>Long Running Operation with Polling</i> pattern <a href=http://restalk-patterns.org/long-running-operation-polling.html target="_blank">described in this blog post</a>. Some known use cases of this pattern are the <i><a href=https://docs.aws.amazon.com/amazonglacier/latest/dev/job-operations.html target="_blank">AWS Glacier REST API</a></i> and the <i><a href=https://docs.microsoft.com/en-us/azure/virtual-machines/linux/create-vm-rest-api target="_blank">Microsoft Azure REST API for Virtual Machines</a></i>.

To see this implementation you can inspect its source code <a href=https://github.com/dchampion/framework/blob/master/src/main/java/com/dchampion/framework/http/AsyncRequestHandler.java>here</a>.

## Identity and Access Management
Identity and access management involves the authentication of <i>subjects</i> (typically humans, but also other systems) as a precondition of access to systems that secure sensitive digital assets like email or bank accounts. Such systems aim to ensure the subject is indeed who he/she/it claims to be prior to granting access to the assets to which the subject is authorized.

Some systems manage identity based on something you <i>have</i> (e.g. a physical key or a dongle), and some even on something you <i>are</i> (e.g. your fingerprint, or the pattern of blood vessels in your retina). But the vast majority of systems today rely on something you <i>know</i>; specifically the combination of a unique identifier and a secret key (commonly known as <i>usernames</i> and <i>passwords</i>). This is unfortunate, because humans are notoriously bad at keeping secrets; either they are too predictable, too visible, or both, making them vulnerable to theft and misuse.
 
 Humans are hardly to blame for this. Most identity management systems put an undue burden on us to invent <i>good</i> secrets (think of password strength and complexity requirements like minimum-length or the use of special characters), much less remember them. We devise clever ways to satisfy the bare-minimum requirements of the system which, perversely, yield worse passwords than the requirements were intended to prevent (<i>Password1!</i> anyone?). The problem is exacerbated by the large number of secure systems we interact with, so we reuse the same password across multiple systems, making us even more vulnerable to loss if a password gets leaked. If that weren't enough, poorly implemented identity management systems are all too often compromised in massive, high-profile data breaches, exposing our passwords to bad actors. Aware of these realities, cyber criminals spare no effort to exploit them.

 The identity management system in this framework addresses these problems in a few practical and elegant ways.
 
 First, rather than imposing self-defeating length or complexity requirements on the user at identity registration time, it determines whether the password s/he selects appears in a list of <i>bad</i> passwords; these include not only commonly-used (and therefore easily guessable) passwords, but also passwords that have previously been leaked in publicly-disclosed data breaches, a list containing some 500,000,000 compromised (or otherwise terrible) passwords. If the proposed password appears in this list, the system prompts the user to select another one. This approach effectively eliminates the the possibility of poor password selection, and does so without imposing arbitrary minimum-length or complexity requirements on the user.

 Second, once registered, this system stores passwords in such a way as to render them virtually useless to cyber criminals if stolen or otherwise compromised. Passwords are scrambled using <a href=https://en.wikipedia.org/wiki/Bcrypt _target="blank">bcrypt</a>, a hashing algorithm specifically designed for password storage, prior to storing them. Breaches of well-known companies such as <i>Ancestry</i>, <i>CafeMom</i>, <i>Comcast</i> and <i>Sony</i> exposed nearly 3,000,000 user accounts. The list of high-profile breaches is much, much longer than this. But what distinguishes these is that they exposed account passwords stored in <i>plaintext</i>! Had these companies used hashing to store account passwords securely, the impact of their breaches would have been much less severe.

 To see a bite-sized implementation of the first approach, and a fuller explanation of its details, see a proof-of-concept (written in <i>Python</i>) in <a href=https://github.com/dchampion/check-pass _target="blank">this repository</a>.
 
 For a deeper dive on the valuable contributions to the areas of password quality and security leveraged by this framework by the likes of Troy Hunt, the Open Web Application Security Project (OWASP), the National Institute of Standards and Technology (NIST), and others, consult these excellent links:

 * <a href=https://www.troyhunt.com/passwords-evolved-authentication-guidance-for-the-modern-era _target="blank">Passwords Evolved: Authentication Guidance for the Modern Era</a>
 * <a href=https://www.troyhunt.com/introducing-306-million-freely-downloadable-pwned-passwords _target="blank">Introducing 306 Million Freely Downloadable Pwned Passwords</a>
 * <a href=https://pages.nist.gov/800-63-3/sp800-63-3.html _target="blank">NIST Digital Identity Guidelines</a>
 * <a href=https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html _target="blank">OWASP password storage cheat-sheet</a>

To see this implementation you can inspect its source code <a href=https://github.com/dchampion/framework/blob/master/src/main/java/com/dchampion/framework/security/PasswordUtils.java>here</a>.