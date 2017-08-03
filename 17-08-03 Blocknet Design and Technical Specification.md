Version control
===============

| Date       | Version number | Comments      |
|------------|----------------|---------------|
| 2017-05-18 | 0.1            | Initial draft |
|            |                |               |

<br>Introduction
================

This document is intended for both a nontechnical and a developer audience,
provided the reader has at least a high-level understanding of what a blockchain
is. The Blocknet’s design and architecture are introduced in a largely
nontechnical way, with the aid of diagrams, and through a step-by-step
exposition of what inter-chain services are and how they would best be built.
But when it comes to how the Blocknet, specifically, is built, sections are
included that are intended specifically for developers, like message sequence
diagrams and API reference documentation. In either case though, the intended
result is a systematic and comprehensive explanation of the Blocknet.

Why we are releasing this document
----------------------------------

We believe that there is no better way to design the best available solutions
than to communicate and to gain insights on our work from multiple perspectives.
We also believe that by not keeping our work private, we stand to gain
enormously from people’s engagement with it and with our code. Thirdly, in an
infrastructural project, it is of paramount importance to engage those who would
use and build upon our technology.

Some have voiced concerns about the perceived risk that competitors could copy
our work and gain the advantage, especially because our design is both
first-to-market and has yet to achieve major traction. Be that as it may, the
combined insights of the crypto and enterprise architecture communities is a
resource that we cannot afford to be isolated from, for the reasons mentioned
above, and so the risk:reward ratio leaves us unconcerned.

Contributors welcome
--------------------

The Blocknet is neither a company nor an exclusive team, it is infrastructure,
and we believe that infrastructure ought to be publicly owned and freely
available.

The Blocknet’s [code is open
source](https://github.com/atcsecure/blocknet/branches), and anyone may
contribute to the Blocknet project.

We welcome collaboration (and that includes contributing to this design
document).

A project such as this stands to benefit the most when a variety of perspectives
and skills come to bear on its design and implementation. To contact the
Blocknet, email <contact@blocknet.co>.

Business case
=============

About the Blocknet
------------------

The Blocknet is infrastructure for the coming “inter-blockchain era,” an
emerging technology epoch characterised primarily by the superseding of the
current API ecosystem with an intrinsically monetizable “token ecosystem.” This
will occur when enabling technologies (that is, “smart contracts” and dapps)
mature to the point of achieving practical inter-blockchain interoperability.

From the perspective of software-as-a-service (SaaS), the token ecosystem
embodies two fundamental advancements: (a) the comparatively frictionless
monetisation of services, and (b) the leveraging of the unique robustness,
decentralization, and security properties of blockchain technology.

From the perspective of blockchain technology, if blockchains are to achieve
their true potential, then broad, generic interoperability between blockchain
services is required. The authors of this paper believe that without inter-chain
interoperability, blockchain-based services will (a) either deliver services
only within the confines of the limited customer base that runs its nodes, or
sacrifice the unique security properties of blockchains in delivering to
centralized entities, and (b) face enduring problems with chain bloat and,
relatedly, the market-related pressure to build further features onto a single
chain.

By creating an “internet of blockchains,” the Blocknet is positioned to enable
the frictionless monetisation of APIs, and in doing so, to empower blockchain
technology by converting its thousands of isolated chains into a token
ecosystem.

Business problem or pain-point
------------------------------

Traditional internet-based services and protocols are comparatively
low-security, and generally require the centralization of functions. In
contrast, blockchains enable one to exploit cryptographic proofs to deliver
“trustless” services, where each participating entity may prove to itself the
certitude of a given outcome, and thus engage with parties without needing to
first trust them.

Yet blockchains cannot immediately achieve their true potential, for the primary
reason that they are not interoperable. There are thousands of blockchains in
existence, yet they currently function like LANs disconnected from the internet,
and have yet to create the circumstances that will foster the era-defining
disruption that generic interconnectivity brings – on a scale similar to how the
internet enabled the emergence of Facebook and Google.

Solution
--------

The Blocknet is foundational infrastructure for the token ecosystem. It provides
true peer-to-peer interoperability between nodes on different blockchains, in
order to enable the following:

-   The delivery of potentially *any* kind of digital service from a node on any
    blockchain to another.

-   The ability for any given blockchain service to function not as an “appcoin”
    but as a “protocol service,” that is, to be consumable by *any other* dapp
    anywhere, instead of only by its community, greatly enlarging the service’s
    market reach and revenue stream.

-   The ability for smart contracts to function not as “dapps” but as “[protocol
    tokens](#service-nodes-protocol--and-application-specific-services),” where
    their code quality may benefit from a broad contributor-base of developers
    from diverse communities, exploit their combined learnings, prevent chain
    bloat and the duplication of code and labour, and deliver services to *the
    entire* blockchain-consuming market, instead of just the set of users of its
    blockchain.

-   The ability to create dapps with a multi-chain architecture, leveraging
    relevant services no matter which chain they are available on, rending
    nugatory the (currently-difficult) choice of blockchain.

-   The capacity for a microservices architecture, where each blockchain
    delivers a single service, integrated with many others in a modular fashion,
    providing simpler component design, easier bugfixing, and easier upgrading.

-   The monetisation of inter-chain and multi-chain services, using their
    intrinsic tokens of value.

-   The full exploitation of the new, cryptoeconomically-driven business models
    ushered in by blockchain technology, in which a business may extract value
    from a “[better than free](http://kk.org/thetechnium/better-than-fre/)”
    model, from monetary policy directly (ICOs, transaction fees, deflationary
    economics, etc), and from a marketplace for its monetized APIs.

The Blocknet shall achieve the above through a combined architectural and
protocol-based approach, the documentation of which is the subject of this
paper.

Design
======

Design objectives
-----------------

The following features shall be designed for, in ascending order:

### Interoperability

First and foremost, the Blocknet is inter-blockchain infrastructure. As such,
its most direct design objective shall be interoperability with an overwhelming
majority of existing and future blockchain implementations. Additionally, it
shall be interoperable with centralized entities in order to make traditional
server-based services available within to token ecosystem.

### Decentralization

To be decentralized is for no one entity to exercise *control* over other
entities in a system. For example, perhaps Bitcoin’s major achievement is – in
broad terms – the decentralization of money, in which no particular entity has
control over (a) the currency’s value, (b) the transferral of funds, and (c) the
keeping of records of account.

Yet Bitcoin currently exists in an ecosystem that is largely centralized,
nullifying many of its benefits in practice. For its potential to be realised, a
decentralized *ecosystem* is required, where entities may do business without
compromise to the disruptive power of decentralized monetary technology.

Put in terms of market appeal, it would be of little value to offer a
centralized ecosystem for the delivery of decentralized services, since (a) this
exists already, in the form of the API ecosystem, and (b) the property of
interest, namely decentralization, would largely be lost.

### Security

Decentralized and monetary services characteristically require security and
determinacy of operation at a level comparable to aeronautical applications. It
is not generally possible to alter or take offline a service that runs on the
edges of its network, on its users’ devices. In a case of theft or of a
bug-related loss of funds, it is not generally possible to refund or reverse a
transaction. For these reasons, the Blocknet requires the highest level of
security and determinacy of operation.

### Trustless service delivery tools 

In the context of blockchains, a frequent consequence of decentralization is
that it is not necessary to trust a counterparty to act honestly over the course
of a transaction. For example, with Bitcoin, one does not need to trust a
middleman to transfer funds or a recipient to report honestly on whether the
payment was received or what its amount is, since no middleman is involved and a
payment’s status is verifiable on a public and unforgeable record.

In the case of inter-chain service delivery, an equal degree of “trustlessness”
is required when payments are made *between* currencies, in order to preserve
this unique feature of blockchain-based payments.

### Simple integration (no coding required)

To maximize interoperability and to reduce friction, integration to the Blocknet
and access to the token ecosystem shall not require modification of stock
wallets or nodes. Note that *consumption* of any specific service delivered
*over* the Blocknet may require coding, but the use of the Blocknet itself shall
not.

### Decentralized integration 

To maximize security and to foster an open, internet-style ecosystem,
integration to the Blocknet and access to the token ecosystem shall not require
the mediation of any central entity (even us). To deliver or consume services
over the Blocknet, consumers shall not be required to (a) use the Blocknet’s
blockchain, (b) use any specific service, or (c) use any service that has a
centralizing effect. (Here “centralizing” is taken to denote a range of
scenarios, from control by a central agent to a sidechains-style centralization
of networks around its network. The latter we describe as “inter-chain
centralized.”)

Note that *consumption* of any specific service delivered *over* the Blocknet
may require the mediation of some central party, but the use of the Blocknet
itself shall not.

### Composability

As far as is possible, the Blocknet shall be built with composabilty and
modularity in mind, in the same vein as inter-chain microservices are envisaged.
Specifically, the key principles of microservice design is to maximise
composability while being mindful of which services will always be consumed
together, in order to avoid building a “distributed monolith.”

### Monetisability

In the token ecosystem, an additional key principle is added to those in the
preceding section: that a service must be monetizable. If not, then (a) it
should either be bundled with a monetizable service into a package, or (b) the
public may lack a reason to run nodes to support your service, since they’d not
be able to derive a revenue stream from it.

Monetisability is as much a question of whether a consumer of your service will
be willing to pay for it as it is a question of whether they might be able to
forcibly consume it for free. In other words, a service’s revenue stream must be
*secured* via some trustless protocol and/or via market-based incentives, or
else it is not likely to be captured.

The Blocknet shall monetise its core services where feasible, offer others for
free, and shall provide various means by which services delivered over the
Blocknet may be monetized.

### Mobility and small footprints

Several scenarios, from mobile apps to embedded IoT devices in the insurance,
health, supply chain, agriculture, automotive telematics and security
industries, stand to leverage the token ecosystem.[^1] However, many of the
use-cases we expect to emerge will require dapps with a very light footprint,
thus unable to host even a single blockchain. The Blocknet shall provide access
to the token ecosystem for such devices, in order that they may harness
blockchain-specific security properties which we feel are mission-critical to
the success of IoT. Specifically, the Blocknet shall enable applications with a
small footprint to consume (and pay for) inter-chain services *without* hosting
a blockchain locally.

[^1]: See the Blocknet’s business overview of February 2015 for details. It is
available upon request from <contact@blocknet.co>.

Architecture
------------

### The Blocknet comprises three Core components

The Blocknet comprises three core components, which function together as the
foundation of a general-purpose inter-chain service infrastructure:

-   **XBridge**, an inter-chain network overlay

-   **XName**, a blockchain router

-   **XChat**, a p2p data transport

These three components are defined as “core” because *any* inter-chain
interoperability solution will necessarily require some means of networking
between nodes on different underlying networks, some means by which nodes may
discover where to route service requests, and some protocol for p2p
communication once a suitable node is located.

To aid the reader in remembering and visualising the complex of components and
services in the Blocknet, a diagram shall be constructed progressively as
elements are introduced. The following diagram shows just the Blocknet’s three
core components.

![Core components v](media/111bfa325e32b9b87b8905cc34dab448.png)

#### XBridge: the inter-chain network overlay

The Blocknet features XBridge, a serverless DHT-based peer-to-peer network. On a
given local machine, nodes on this network are integrated with nodes on *other*
networks, making our network an inter-chain network overlay. This enables
lookup, location, and broadcast between nodes on any blockchain network.

##### Context diagram

![](media/4a2b58ea85cbaa74650517119da48a8f.png)

For technical documentation, refer to the **Technical specification** section.

##### Implementation

>   **Current:** the network overlay code is implemented in both XBridgep2p.exe
>   and in the Blocknet wallet. It is not monetized.

>   **Future:** this may be modularised in the codebase, though it is unlikely
>   to be released as a standalone application, since it will interoperate with
>   other components to deliver **Core services**.

#### XName: the blockchain router

An ecosystem of inter-chain services requires a means of routing messages to the
correct blockchain, which, in the Blocknet, shall be achieved via an inter-chain
address system. Blockchain routing is in its elementary stages and requires
exploration by the broader crypto community. Pioneering work by **0X** and by
**Uport** is recommended to those interested in the subject.

For technical documentation, refer to the **Technical specification** section.

##### Implementation

>   **Current:** the blockchain router is implemented in both XBridgep2p.exe and
>   in the Blocknet wallet, along with the other core services.

>   **Future:** this component is likely to always interoperate with other
>   components to deliver **Core services**, and so will not necessarily be made
>   deployable independently. However, it may be, if sufficient progress is made
>   to render blockchain routing monetizable, since its monetisation will enable
>   the service to reflect its own running costs, to allow competition between
>   routing services, and to incentivise the technological advancement of the
>   service. If monetized, the router component may additionally integrate with
>   other components on their own blockchain network.

#### XChat: a peer-to-peer data transport

The delivery of digital services requires a means of sending and receiving both
messages and the service’s payload itself. As such, the Blocknet features XChat,
an end-to-end-encrypted, peer-to-peer messaging module that supports both
one-to-one messages and group messages. (Broadcast messages are supported by the
Error! Reference source not found..)

The requirements for communication and for digital service delivery vary with
the nature of the service. Privacy, bandwidth, latency, persistence, and the
absence or presence of intermediaries are all variables. As such, this service
is anticipated to mature into several data transport technologies. At this very
early stage though, a supremely private, fast, peer-to-peer solution seems
adequate.

Technical documentation is available in the **Technical specification** section.

##### Implementation

>   **Current:** the data transport is implemented in both XBridgep2p.exe and in
>   the Blocknet wallet along with the other core services.

>   **Future:** this may be modularised in the codebase, and if it is
>   monetizable as a standalone application, may be released as such.

### Core services achieved by the integration of three Core components

The Blocknet comprises three core components, which function together as the
foundation of a general-purpose inter-chain service infrastructure:

-   **XBridge**, an inter-chain network overlay

-   **XName**, a blockchain router

-   **XChat**, a p2p data transport

These three components are defined as “core” because *any* inter-chain
interoperability solution will necessarily require some means of networking
between nodes on different underlying networks, some means by which nodes may
discover where to route service requests, and some protocol for p2p
communication once a suitable node is located.

To aid the reader in remembering and visualising the complex of components and
services in the Blocknet, a diagram shall be constructed progressively as
elements are introduced. The following diagram shows just the Blocknet’s three
core components.

![Core components v](media/111bfa325e32b9b87b8905cc34dab448.png)

#### XBridge: the inter-chain network overlay

The Blocknet features XBridge, a serverless DHT-based peer-to-peer network. On a
given local machine, nodes on this network are integrated with nodes on *other*
networks, making our network an inter-chain network overlay. This enables
lookup, location, and broadcast between nodes on any blockchain network.

##### Context diagram

![](media/4a2b58ea85cbaa74650517119da48a8f.png)

For technical documentation, refer to the **Technical specification** section.

##### Implementation

>   **Current:** the network overlay code is implemented in both XBridgep2p.exe
>   and in the Blocknet wallet. It is not monetized.

>   **Future:** this may be modularised in the codebase, though it is unlikely
>   to be released as a standalone application, since it will interoperate with
>   other components to deliver **Core services**.

#### XName: the blockchain router

An ecosystem of inter-chain services requires a means of routing messages to the
correct blockchain, which, in the Blocknet, shall be achieved via an inter-chain
address system. Blockchain routing is in its elementary stages and requires
exploration by the broader crypto community. Pioneering work by **0X** and by
**Uport** is recommended to those interested in the subject.

For technical documentation, refer to the **Technical specification** section.

##### Implementation

>   **Current:** the blockchain router is implemented in both XBridgep2p.exe and
>   in the Blocknet wallet, along with the other core services.

>   **Future:** this component is likely to always interoperate with other
>   components to deliver **Core services**, and so will not necessarily be made
>   deployable independently. However, it may be, if sufficient progress is made
>   to render blockchain routing monetizable, since its monetisation will enable
>   the service to reflect its own running costs, to allow competition between
>   routing services, and to incentivise the technological advancement of the
>   service. If monetized, the router component may additionally integrate with
>   other components on their own blockchain network.

#### XChat: a peer-to-peer data transport

The delivery of digital services requires a means of sending and receiving both
messages and the service’s payload itself. As such, the Blocknet features XChat,
an end-to-end-encrypted, peer-to-peer messaging module that supports both
one-to-one messages and group messages. (Broadcast messages are supported by the
Error! Reference source not found..)

The requirements for communication and for digital service delivery vary with
the nature of the service. Privacy, bandwidth, latency, persistence, and the
absence or presence of intermediaries are all variables. As such, this service
is anticipated to mature into several data transport technologies. At this very
early stage though, a supremely private, fast, peer-to-peer solution seems
adequate.

Technical documentation is available in the **Technical specification** section.

##### Implementation

>   **Current:** the data transport is implemented in both XBridgep2p.exe and in
>   the Blocknet wallet along with the other core services.

>   **Future:** this may be modularised in the codebase, and if it is
>   monetizable as a standalone application, may be released as such.

### Core services

Monetizable inter-chain services require three core infrastructural services:

-   **Service lookup:** a way of discovering peers to deliver or consume a
    service

-   **Inter-chain messaging:** a way of delivering a digital service

-   **Decentralized exchange:** a way of monetising the delivery of the service

These services are *orchestrations* of the **Core components**, and as such may
be represented on the apexes of the previous diagram’s triangle, as follows:

![C:\\Users\\arlyn\\AppData\\Local\\Microsoft\\Windows\\INetCacheContent.Word\\Core services and components v.1.0.png](media/ec42d14678f8ae46dd50fb2831efa2be.png)

#### Service lookup

Inter-chain service lookup service is an integration of the **Current:** the
network overlay code is implemented in both XBridgep2p.exe and in the Blocknet
wallet. It is not monetized.

>   **Future:** this may be modularised in the codebase, though it is unlikely
>   to be released as a standalone application, since it will interoperate with
>   other components to deliver **Core services**.

XName: the blockchain router, the **peer-to-peer data transport**, and the
Error! Reference source not found. components. It may be abstracted into an API
façade.

Like the traditional internet, parties need to look up and locate each other in
order to interoperate. Thus, an analogue of the Domain Name System (DNS) is
required. Unlike the traditional internet though, services are delivered
peer-to-peer and generally by any node on a network, rather than a minimum
number of servers, and so in order to request a service it will
characteristically only be required to locate *any* node on a given blockchain
network. Hence, “chain codes” are the primary requirement, along with other
secondary properties.

It is assumed that services shall generally be *delivered* to a specific node
and to that node only.

##### Message steps

Typical steps for service lookup are:

1.  find any peers on the network overlay

2.  get chainId and other properties from the blockchain router

3.  find a peer on the correct chain, over the network overlay

4.  switch to XChat; get a list of the peer’s services

5.  request a service

##### Context diagram

The above steps imply the following high-level architecture:

![](media/532c7ac17abbcc48a936b882acce8406.png)

Technical documentation is available in the **Technical specification** section.

##### Implementation

>   **Current:** service lookup is currently implemented either as part of
>   XBridgep2p.exe or embedded into the Blocknet wallet. At the Blocknet’s
>   current stage of development, the only application implemented is
>   decentralized exchange, which requires only that nodes filter by currency
>   pair. As such, a more general-purpose lookup service remains to be built.

>   **Future:** upon suitable exploration and consensus by the crypto community,
>   development of a generic lookup service is planned. Furthermore, to simplify
>   consumers’ integration with the underlying components, service lookup may
>   become embodied in an API façade. Whether this will be a single façade for
>   all the core services, or a distinct façade specifically for lookup, is
>   probably a function of time, maturity, and consumer demand.

#### Inter-chain messaging

Inter-chain messaging is an integration of the Error! Reference source not
found. and the **XChat: a** peer-to-peer data transport, and is a matter of a
service provider and consumer locating one another, communicating, and the
service being delivered.

This service is built under the assumption that consumers shall actively find
services, while service providers shall passively be locatable.

On public peer-to-peer networks it cannot be assumed that every entity
presenting itself as a service provider or consumer will act in good faith, and
so for most services, it will be necessary to ensure both that the service’s
payload is legitimate and that the consumer cannot receive it without also
making payment. In other words, services must function *atomically*.

A planned way to achieve this is through the use of zero-knowledge proofs. As
the notes on BIP-0199 state, “[v]arious practical zero-knowledge proving systems
exist which can be used to guarantee that a hash preimage derives valuable
information. As an example, a zero-knowledge proof can be used to prove that a
hash preimage acts as a decryption key for an encrypted sudoku puzzle solution.
(See pay-to-sudoku for a concrete example of such a protocol.)“ Note, for the
sake of clarity, that a simple digital signature scheme set up to prove that the
service provider is in fact who the consumer thinks it is constitutes a
zero-knowledge proof, in the sense that the service provider’s private key is
not revealed, yet the consumer may prove to itself the identity of the service
provider. The actual proof-schemes implemented on one service or another can be
expected to vary with the particulars of what sort of proof is adequate for the
nature of the service.

##### Message steps

Typical steps in the inter-chain messaging service are:

1.  find a service over the network overlay and request a service, as per the
    preceding section

2.  over XChat, the service provider supplies a zero-knowledge proof of the
    payload's legitimacy – that is, by creating a proof over some set of
    assertions that sufficiently ensures the payload’s legitimacy

3.  the consumer accepts the service

4.  the service provider proceeds to the decentralized exchange service to
    commence service-delivery.

In the interest of minimising app footprints or for simplifying consumption,
inter-chain messaging may demand a distinct API façade. Use-cases where this
seems pertinent are where services are free and where chain lookup can be
hardcoded, for example, a decentralized chat app.

##### Context diagram

The above implies the following high-level architecture:

![C:\\Users\\arlyn\\AppData\\Local\\Microsoft\\Windows\\INetCacheContent.Word\\Inter-chain messaging context diagram.png](media/2e273304f3161af91e254439462eb8c7.png)

##### Implementation

>   **Current:** developers may (a) embed XChat into their applications, and (b)
>   exploit the network overlay, either through the XBridge standalone
>   application or in its embedded form in the Blocknet wallet.

>   **Future:** components shall be modularised and APIs written, and in
>   addition, potentially an API façade abstracting and orchestrating the two
>   components into an explicitly defined service.

#### Decentralized exchange

Decentralized exchange is a trustless, atomic means of exchanging currency for
*either* another currency or for a service. It is an orchestration of the
**peer-to-peer data transport** and at least two wallets or blockchain nodes in,
essentially, an implementation of Noel Tiernan’s atomic exchange protocol. This
protocol exploits the creation of a secret, the knowledge of which is required
for the spending of funds, *and* which cannot fail to be disclosed when funds
are spent. Thus, if its creator spends a counterparty’s funds, then the
counterparty possesses the secret and may spend the creator’s funds in return.

##### Preceding work

The first version of the protocol was shown to be vulnerable to a
malleability-based extortion attack, and later rectified, in the
Bitcoin-and-clones ecosystem, with the introduction of the opcode
OP_CHECKLOCKTIMEVERIFY. A design utilising the latter is detailed in Kay
Kurokawa’s blog on the subject. Finally, we add to this protocol the use of a
decryption key or secure hash function *as* the secret, in order for the
revealing of the secret to support the consumption of a previously-supplied
encrypted digital good, or the verification of some truth-claim. This, in
conjunction with the use of zero-knowledge proofs in the preceding section to
allow a consumer to verify the credibility of a digital good in advance of
receiving it, achieves *the trustless consumption of monetised goods and
services*. As such, it is a *general* monetised service protocol.

##### Protocol Steps

Conceptually, the protocol steps are as follows:

1.  The service provider creates either a decryption key (for digital goods), a
    digital signature or cryptographic hash of some file (for truth-claim
    verification), or a random number (for coin trading), and uses it as the
    protocol’s secret.

2.  The service provider creates an “exchange” transaction with the rule “this
    transaction may be spent by the consumer either if (s)he supplies the
    secret, or if both the consumer and service provider sign the transaction.”

3.  The service provider creates a fallback mechanism in the form of a second,
    “refund” transaction, with the rule “send the first transaction’s output to
    the service provider’s address, but not earlier than (*x*) amount of time
    from now.”

4.  The service provider requests that the consumer sign the refund transaction,
    in order to meet the alternative requirement in the exchange transaction
    that it may be redeemed if both consumer and service provider sign it.

5.  The consumer signs the refund transaction and returns it to the service
    provider.

    1.  *Note: this enables the service provider to reclaim its coins (if any)
        after the specified time period, in the event that the consumer abandons
        the exchange or another factor causes it to fail to complete.*

6.  The service provider broadcasts the exchange transaction.

    1.  *Note: the consumer may now “spend” this transaction if (s)he is given
        the secret.*

7.  The consumer creates her own “exchange” transaction, as in step 2, except on
    her own blockchain.

    1.  *Note: this transaction requires the* same *secret to be revealed in
        order for it to be spent – which only the service provider is in
        possession of at this stage.*

8.  The consumer creates her own “refund” transaction, as in step 3.

9.  The consumer requests that the service provider sign her refund transaction,
    in order to meet the alternative requirement in the exchange transaction
    that it may be redeemed if both consumer and service provider sign it.

10. The service provider signs the refund transaction and returns it to the
    consumer.

    1.  *Note: this enables the consumer to reclaim her coins in the event that
        the service provider fails to redeem them, since otherwise the secret
        would not be revealed to the consumer and she would thus not be able to
        consume the service or receive coins in a trade.*

11. The consumer broadcasts her exchange transaction

    1.  *Note: the service provider may now spend the consumer’s coins, since it
        possesses the secret.*

    2.  *Note: by spending the consumer’s coins, the service provider reveals
        the secret publicly, and thus the consumer may now consume the service.*

    3.  *Note: if the service provider would prefer to cancel the exchange, it
        may broadcast its refund transaction.*

12. The service provider spends the consumer’s exchange transaction, revealing
    the secret.

    1.  *Note: if the service provider fails to spend her exchange transaction,
        then the consumer may broadcast her refund transaction and receive the
        coins back after the specified time period.*

    2.  *Note: the servce provider must spend the consumer’s exchange
        transaction within the time period specified in her refund transaction,
        or else the consumer is free to refund herself.*

13. The consumer uses the secret either to spend the service provider’s exchange
    transaction, or to decrypt a file, or to verify a fact.

    1.  *Note: in the case of a coin trade, the consumer must spend the service
        provider’s exchange transaction within the time period specified in its
        refund transaction, or else the service provider is free to refund
        itself.*

##### Message steps

As implemented in the Blocknet’s components, decentralized exchange typically
involves the following steps:

1.  After the consumer accepts a service as per the steps in the **Inter-chain
    messaging** section, the service provider takes protocol steps 1-3, and
    then, over XChat, step 4.

2.  The consumer takes protocol step 5 over XChat.

3.  The service provider takes protocol step 6 over its native blockchain
    network.

4.  The consumer takes protocol steps 7-8, and then, over XChat, step 9.

5.  The service provider takes protocol step 10 over XChat.

6.  The consumer and service provider take protocol steps 11-13 over their
    respective native blockchain networks.

Note that these steps only concern the decentralized exchange *service*. The
decentralized exchange *application*, like most applications, requires several
additional non-core services in order to function, specifically, order
broadcast, order matching, antispam measures, and trade fee collection.

##### Context diagram

The above steps imply the following relations between components on a local
machine:

![](media/ef3c6b92304bbf7f71ff84171a8f7686.png)

##### Implementation

>   **Current:** the decentralized exchange service is embedded in
>   XBridgep2p.exe and an early-stage API is available, concurrently supporting
>   the decentralized exchange *application*.

>   **Future:** the service shall be abstracted from the decentralized exchange
>   application, and an API façade built to orchestrate XChat with the non-core
>   services supporting the application.

, accompanied by several Auxiliary services and **Additional components**. These
services – and any number of second-party services – may be orchestrated into
[inter-chain applications](#use-cases)**.**

The components shall be introduced first, followed by the services.

### What does inter-chain architecture look like?

In general, inter-blockchain architecture will always involve at least two
discrete blockchain networks, and some additional entity or function to deliver
interoperability. Since blockchain networks are decentralized and distributed,
interoperability component(s) are required to either run on, or interface with,
nodes at the edge of each network.

![Generic inter-chain v](media/275c01997ceb96bb4110db05963ee077.png)

Various projects have proposed solutions of the following kinds:

-   **traditional technology:** a centralized intermediary (e.g. Poloniex.com)

-   **maximalists:** a decentralized *network* which functions, as a unit, as a
    centralized intermediary (e.g. Bitcoin in a sidechains context)

-   **proprietary code** (i.e. wallets, smart contracts, or bolt-ons to wallets)
    that achieve blockchain interoperability *only* between nodes running this
    code (i.e. BTCrelay)

-   **a walled garden:** inter-chain protocols only between instances of some
    custom blockchain, which locks developers into cloning and building upon it,
    in order to exploit inter-chain services.

None of the above varieties of inter-chain technology are both *generic* and
*decentralized*. That is, they either do not provide support for an open-ended
variety of services (including those on *existing* blockchains), or they fail to
provide such support without centralizing control in some way pertinent to the
game-theoretic dynamic of the service.

As per the Blocknet’s **Design objectives**, a satisfactory solution must be
both generic and decentralized. We achieve this by “first principles,” that is,
by exploiting aspects of the nature of the inter-chain scenario itself.

#### Distributed network architecture

Firstly, of unambiguous importance is that any inter-chain component(s) must
exist on the edges of the networks they interoperate with. This distributes the
service, and in a such a way that it is not only distributed in terms of its
network architecture, but also distributed *in relation to* its deliverers and
consumers, who thereby form its links to other blockchain networks.

![Distributed inter-chain v](media/16b5967035304df560e3197d1d28955d.png)

#### Decentralized actors

Secondly and relatedly, an act of delivering or consuming an inter-chain service
must be self-sovereign, that is, not subject to control by a third party.
Architecturally speaking (that is, apart from protocol design), the most direct
and secure means to achieve this is for nodes of the inter-chain service
component and either the network consuming or delivering it, or both, to *exist
on the same local machine*. The extent to which this is necessary – and to which
it impacts the footprint of an inter-chain service – will vary, ranging from a
requirement to run full nodes, to SPV nodes, to merely signing transactions,
through to, at a minimum, querying a blockchain explorer website or other
centralized oracle for low-security purposes. The latter shall be considered a
limit-case for the applicability of the term “inter-chain.”

As such, the full range of local architecture requirements is evinced. In every
case other than the limit case, some manner of direct participation in both a
delivery and a consumption network is required for each actor to participate in
a decentralized fashion. This may be graphically indicated by iterating upon the
previous diagram:

![Decentralised inter-chain v](media/9cef07afbf2b97a17e40cf797ee5ed7e.png)

#### No blockchain lock-in

While every inter-chain service must be delivered from nodes on some chain,
inter-chain infrastructure must not limit *which* blockchain a given service may
run upon, or else all that is achieved is essentially a client-server model,
with the not-so-novel property that both parties may be distributed entities. We
term this pitfall “inter-chain centralization.” To avoid it, a true internet of
blockchains – and one that can support a token ecosystem – must enable services
to be delivered or consumed from any blockchain.

This chain-agnostic notion motivates for the careful minimising of integration
requirements and app footprint. For example, if the Blocknet were to require
that every consumer of an inter-chain service maintain a copy of the Blocknet’s
blockchain, possibly in addition to the service provider’s blockchain, then its
usefulness would be rather limited.

This aspect of inter-chain infrastructure design will come to bear chiefly upon
the monetized delivery of a service, since, firstly, on a peer-to-peer network,
actors are untrusted and it is necessary for payment and service-delivery to be
atomic. Secondly, a node must be paid in its native token by a node with a
different native token, and so they will have to be exchanged, and decentralized
exchange requires a high degree of security and code quality.

#### Summary

The above considerations yield three guiding principles for the design of the
Blocknet’s components:

1.  inter-chain infrastructural services must run on the edges of *both* their
    network(s) and any service-delivery and consumption networks.

2.  architecturally speaking, service-decentralization is most easily achieved
    by running components required for either the delivery or the consumption of
    a service on the same local machine.

3.  inter-chain infrastructural services must limit their integration
    requirements and footprint where possible.

### Core components

The Blocknet comprises three core components, which function together as the
foundation of a general-purpose inter-chain service infrastructure:

-   [XBridge](#xbridge-the-inter-chain-network-overlay-2), an inter-chain
    network overlay

-   [XName](#xname-the-blockchain-router-2), a blockchain router

-   [XChat](#xchat-a-peer-to-peer-data-transport-2), a p2p data transport

These three components are defined as “core” because *any* inter-chain
interoperability solution will necessarily require some means of networking
between nodes on different underlying networks, some means by which nodes may
discover where to route service requests, and some protocol for p2p
communication once a suitable node is located.

To aid the reader in remembering and visualising the complex of components and
services in the Blocknet, a diagram shall be constructed progressively as
elements are introduced. The following diagram shows just the Blocknet’s three
core components.

![Core components v](media/111bfa325e32b9b87b8905cc34dab448.png)

#### XBridge: the inter-chain network overlay

The Blocknet features XBridge, a serverless DHT-based peer-to-peer network. On a
given local machine, nodes on this network are integrated with nodes on *other*
networks, making our network an inter-chain network overlay. This enables
lookup, location, and broadcast between nodes on any blockchain network.

##### Context diagram

![](media/4a2b58ea85cbaa74650517119da48a8f.png)

For technical documentation, refer to the **Technical specification** section.

##### Implementation

>   **Current:** the network overlay code is implemented in both XBridgep2p.exe
>   and in the Blocknet wallet. It is not monetized.

>   **Future:** this may be modularised in the codebase, though it is unlikely
>   to be released as a standalone application, since it will interoperate with
>   other components to deliver **Core services**.

#### XName: the blockchain router

An ecosystem of inter-chain services requires a means of routing messages to the
correct blockchain, which, in the Blocknet, shall be achieved via an inter-chain
address system. Blockchain routing is in its elementary stages and requires
exploration by the broader crypto community. Pioneering work by
[0X](https://www.0xproject.com/whitepaper/0x_white_paper.pdf) and by
[Uport](https://medium.com/uport/mnid-a-safer-way-of-encoding-blockchain-addresses-in-a-multi-chain-world-4222e7b62714)
is recommended to those interested in the subject.

For technical documentation, refer to the **Technical specification** section.

##### Implementation

>   **Current:** the blockchain router is implemented in both XBridgep2p.exe and
>   in the Blocknet wallet, along with the other core services.

>   **Future:** this component is likely to always interoperate with other
>   components to deliver **Core services**, and so will not necessarily be made
>   deployable independently. However, it may be, if sufficient progress is made
>   to render blockchain routing monetizable, since its monetisation will enable
>   the service to reflect its own running costs, to allow competition between
>   routing services, and to incentivise the technological advancement of the
>   service. If monetized, the router component may additionally integrate with
>   other components on their own blockchain network.

#### XChat: a peer-to-peer data transport

The delivery of digital services requires a means of sending and receiving both
messages and the service’s payload itself. As such, the Blocknet features XChat,
an end-to-end-encrypted, peer-to-peer messaging module that supports both
one-to-one messages and group messages. (Broadcast messages are supported by the
Error! Reference source not found..)

The requirements for communication and for digital service delivery vary with
the nature of the service. Privacy, bandwidth, latency, persistence, and the
absence or presence of intermediaries are all variables. As such, this service
is anticipated to mature into several data transport technologies. At this very
early stage though, a supremely private, fast, peer-to-peer solution seems
adequate.

Technical documentation is available in the **Technical specification** section.

##### Implementation

>   **Current:** the data transport is implemented in both XBridgep2p.exe and in
>   the Blocknet wallet along with the other core services.

>   **Future:** this may be modularised in the codebase, and if it is
>   monetizable as a standalone application, may be released as such.

### Core services

Monetizable inter-chain services require three core infrastructural services:

-   **Service lookup:** a way of discovering peers to deliver or consume a
    service

-   **Inter-chain messaging:** a way of delivering a digital service

-   **Decentralized exchange:** a way of monetising the delivery of the service

These services are *orchestrations* of the **Core components**, and as such may
be represented on the apexes of the previous diagram’s triangle, as follows:

![C:\\Users\\arlyn\\AppData\\Local\\Microsoft\\Windows\\INetCacheContent.Word\\Core services and components v.1.0.png](media/ec42d14678f8ae46dd50fb2831efa2be.png)

#### Service lookup

Inter-chain service lookup service is an integration of the **Current:** the
network overlay code is implemented in both XBridgep2p.exe and in the Blocknet
wallet. It is not monetized.

>   **Future:** this may be modularised in the codebase, though it is unlikely
>   to be released as a standalone application, since it will interoperate with
>   other components to deliver **Core services**.

XName: the blockchain router, the [peer-to-peer data
transport](#xchat-a-peer-to-peer-data-transport-2), and the Error! Reference
source not found. components. It may be abstracted into an API façade.

Like the traditional internet, parties need to look up and locate each other in
order to interoperate. Thus, an analogue of the Domain Name System (DNS) is
required. Unlike the traditional internet though, services are delivered
peer-to-peer and generally by any node on a network, rather than a minimum
number of servers, and so in order to request a service it will
characteristically only be required to locate *any* node on a given blockchain
network. Hence, “chain codes” are the primary requirement, along with other
secondary properties.

It is assumed that services shall generally be *delivered* to a specific node
and to that node only.

##### Message steps

Typical steps for service lookup are:

1.  find any peers on the network overlay

2.  get chainId and other properties from the blockchain router

3.  find a peer on the correct chain, over the network overlay

4.  switch to XChat; get a list of the peer’s services

5.  request a service

##### Context diagram

The above steps imply the following high-level architecture:

![](media/532c7ac17abbcc48a936b882acce8406.png)

Technical documentation is available in the **Technical specification** section.

##### Implementation

>   **Current:** service lookup is currently implemented either as part of
>   XBridgep2p.exe or embedded into the Blocknet wallet. At the Blocknet’s
>   current stage of development, the only application implemented is
>   decentralized exchange, which requires only that nodes filter by currency
>   pair. As such, a more general-purpose lookup service remains to be built.

>   **Future:** upon suitable exploration and consensus by the crypto community,
>   development of a generic lookup service is planned. Furthermore, to simplify
>   consumers’ integration with the underlying components, service lookup may
>   become embodied in an API façade. Whether this will be a single façade for
>   all the core services, or a distinct façade specifically for lookup, is
>   probably a function of time, maturity, and consumer demand.

#### Inter-chain messaging

Inter-chain messaging is an integration of the Error! Reference source not
found. and the **XChat: a** peer-to-peer data transport, and is a matter of a
service provider and consumer locating one another, communicating, and the
service being delivered.

This service is built under the assumption that consumers shall actively find
services, while service providers shall passively be locatable.

On public peer-to-peer networks it cannot be assumed that every entity
presenting itself as a service provider or consumer will act in good faith, and
so for most services, it will be necessary to ensure both that the service’s
payload is legitimate and that the consumer cannot receive it without also
making payment. In other words, services must function *atomically*.

A planned way to achieve this is through the use of zero-knowledge proofs. As
the notes on
[BIP-0199](https://github.com/bitcoin/bips/blob/master/bip-0199.mediawiki)
state, “[v]arious practical zero-knowledge proving systems exist which can be
used to guarantee that a hash
[preimage](http://www.mathwords.com/p/pre_image_of_a_transformation.htm) derives
valuable information. As an example, a zero-knowledge proof can be used to prove
that a hash preimage acts as a decryption key for an encrypted sudoku puzzle
solution. (See [pay-to-sudoku](https://github.com/zcash/pay-to-sudoku) for a
concrete example of such a protocol.)“ Note, for the sake of clarity, that a
simple digital signature scheme set up to prove that the service provider is in
fact who the consumer thinks it is constitutes a zero-knowledge proof, in the
sense that the service provider’s private key is not revealed, yet the consumer
may prove to itself the identity of the service provider. The actual
proof-schemes implemented on one service or another can be expected to vary with
the particulars of what sort of proof is adequate for the nature of the service.

##### Message steps

Typical steps in the inter-chain messaging service are:

1.  find a service over the network overlay and request a service, as per the
    preceding section

2.  over XChat, the service provider supplies a zero-knowledge proof of the
    payload's legitimacy – that is, by creating a proof over some set of
    assertions that sufficiently ensures the payload’s legitimacy

3.  the consumer accepts the service

4.  the service provider proceeds to the decentralized exchange service to
    commence service-delivery.

In the interest of minimising app footprints or for simplifying consumption,
inter-chain messaging may demand a distinct API façade. Use-cases where this
seems pertinent are where services are free and where chain lookup can be
hardcoded, for example, a decentralized chat app.

##### Context diagram

The above implies the following high-level architecture:

![C:\\Users\\arlyn\\AppData\\Local\\Microsoft\\Windows\\INetCacheContent.Word\\Inter-chain messaging context diagram.png](media/2e273304f3161af91e254439462eb8c7.png)

##### Implementation

>   **Current:** developers may (a) embed XChat into their applications, and (b)
>   exploit the network overlay, either through the XBridge standalone
>   application or in its embedded form in the Blocknet wallet.

>   **Future:** components shall be modularised and APIs written, and in
>   addition, potentially an API façade abstracting and orchestrating the two
>   components into an explicitly defined service.

#### Decentralized exchange

Decentralized exchange is a trustless, atomic means of exchanging currency for
*either* another currency or for a service. It is an orchestration of the
[peer-to-peer data transport](#xchat-a-peer-to-peer-data-transport-2) and at
least two wallets or blockchain nodes in, essentially, an implementation of
[Noel Tiernan’s atomic exchange
protocol](https://bitcointalk.org/index.php?topic=193281.msg2224949#msg2224949).
This protocol exploits the creation of a secret, the knowledge of which is
required for the spending of funds, *and* which cannot fail to be disclosed when
funds are spent. Thus, if its creator spends a counterparty’s funds, then the
counterparty possesses the secret and may spend the creator’s funds in return.

##### Preceding work

The first version of the protocol was shown to be vulnerable to a
[malleability-based extortion
attack](https://bitcointalk.org/index.php?topic=946174.msg10368660#msg10368660),
and later rectified, in the Bitcoin-and-clones ecosystem, with the introduction
of the opcode
[OP_CHECKLOCKTIMEVERIFY](https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki).
A design utilising the latter is detailed in Kay Kurokawa’s [blog on the
subject](http://kaykurokawa.blogspot.co.uk/2015/10/atomic-cross-chain-transfer-overview.html).
Finally, we add to this protocol the use of a decryption key or secure hash
function *as* the secret, in order for the revealing of the secret to support
the consumption of a previously-supplied encrypted digital good, or the
verification of some truth-claim. This, in conjunction with the use of
zero-knowledge proofs in the preceding section to allow a consumer to verify the
credibility of a digital good in advance of receiving it, achieves *the
trustless consumption of monetised goods and services*. As such, it is a
*general* monetised service protocol.

##### Protocol Steps

Conceptually, the protocol steps are as follows:

1.  The service provider creates either a decryption key (for digital goods), a
    digital signature or cryptographic hash of some file (for truth-claim
    verification), or a random number (for coin trading), and uses it as the
    protocol’s secret.

2.  The service provider creates an “exchange” transaction with the rule “this
    transaction may be spent by the consumer either if (s)he supplies the
    secret, or if both the consumer and service provider sign the transaction.”

3.  The service provider creates a fallback mechanism in the form of a second,
    “refund” transaction, with the rule “send the first transaction’s output to
    the service provider’s address, but not earlier than (*x*) amount of time
    from now.”

4.  The service provider requests that the consumer sign the refund transaction,
    in order to meet the alternative requirement in the exchange transaction
    that it may be redeemed if both consumer and service provider sign it.

5.  The consumer signs the refund transaction and returns it to the service
    provider.

    1.  *Note: this enables the service provider to reclaim its coins (if any)
        after the specified time period, in the event that the consumer abandons
        the exchange or another factor causes it to fail to complete.*

6.  The service provider broadcasts the exchange transaction.

    1.  *Note: the consumer may now “spend” this transaction if (s)he is given
        the secret.*

7.  The consumer creates her own “exchange” transaction, as in step 2, except on
    her own blockchain.

    1.  *Note: this transaction requires the* same *secret to be revealed in
        order for it to be spent – which only the service provider is in
        possession of at this stage.*

8.  The consumer creates her own “refund” transaction, as in step 3.

9.  The consumer requests that the service provider sign her refund transaction,
    in order to meet the alternative requirement in the exchange transaction
    that it may be redeemed if both consumer and service provider sign it.

10. The service provider signs the refund transaction and returns it to the
    consumer.

    1.  *Note: this enables the consumer to reclaim her coins in the event that
        the service provider fails to redeem them, since otherwise the secret
        would not be revealed to the consumer and she would thus not be able to
        consume the service or receive coins in a trade.*

11. The consumer broadcasts her exchange transaction

    1.  *Note: the service provider may now spend the consumer’s coins, since it
        possesses the secret.*

    2.  *Note: by spending the consumer’s coins, the service provider reveals
        the secret publicly, and thus the consumer may now consume the service.*

    3.  *Note: if the service provider would prefer to cancel the exchange, it
        may broadcast its refund transaction.*

12. The service provider spends the consumer’s exchange transaction, revealing
    the secret.

    1.  *Note: if the service provider fails to spend her exchange transaction,
        then the consumer may broadcast her refund transaction and receive the
        coins back after the specified time period.*

    2.  *Note: the servce provider must spend the consumer’s exchange
        transaction within the time period specified in her refund transaction,
        or else the consumer is free to refund herself.*

13. The consumer uses the secret either to spend the service provider’s exchange
    transaction, or to decrypt a file, or to verify a fact.

    1.  *Note: in the case of a coin trade, the consumer must spend the service
        provider’s exchange transaction within the time period specified in its
        refund transaction, or else the service provider is free to refund
        itself.*

##### Message steps

As implemented in the Blocknet’s components, decentralized exchange typically
involves the following steps:

1.  After the consumer accepts a service as per the steps in the **Inter-chain
    messaging** section, the service provider takes protocol steps 1-3, and
    then, over XChat, step 4.

2.  The consumer takes protocol step 5 over XChat.

3.  The service provider takes protocol step 6 over its native blockchain
    network.

4.  The consumer takes protocol steps 7-8, and then, over XChat, step 9.

5.  The service provider takes protocol step 10 over XChat.

6.  The consumer and service provider take protocol steps 11-13 over their
    respective native blockchain networks.

Note that these steps only concern the decentralized exchange *service*. The
decentralized exchange *application*, like most applications, requires several
additional non-core services in order to function, specifically, order
broadcast, order matching, antispam measures, and trade fee collection.

##### Context diagram

The above steps imply the following relations between components on a local
machine:

![](media/ef3c6b92304bbf7f71ff84171a8f7686.png)

##### Implementation

>   **Current:** the decentralized exchange service is embedded in
>   XBridgep2p.exe and an early-stage API is available, concurrently supporting
>   the decentralized exchange *application*.

>   **Future:** the service shall be abstracted from the decentralized exchange
>   application, and an API façade built to orchestrate XChat with the non-core
>   services supporting the application.

### Additional components

On a given local machine, the three core services introduced in the preceding
section may interact with any one or a combination of the following
component-types, which may be on several blockchains:

1.  **full nodes:** “regular” full-featured nodes and wallets

2.  **light nodes:** SPV nodes and those which are even lighter (e.g. those that
    merely sign transactions)

3.  **service nodes:** nodes with special features to provide a given service
    over and above regular blockchain work

These component types are generally third-party integrations not built or
maintained by the Blocknet. Nonetheless, they provide a necessary function in
the Blocknet, namely interacting with their native blockchains, without which
the Blocknet would not achieve interoperability without duplicating it on its
own components – a highly inefficient approach.

The three core components and services, plus any additional node-types consuming
or delivering an inter-chain service, are thus representable as follows:

![C:\\Users\\arlyn\\AppData\\Local\\Microsoft\\Windows\\INetCacheContent.Word\\Additional components, core services, and core components v.1.0-04.png](media/cce3ebb90fda7d5e6c261d0948a5d350.png)

### Service nodes: protocol- and application-specific services

[Service nodes](#additional-components) deserve elaboration. Inter-chain dapp
may require additional services which (a) utilise the core services and (b)
supplement them with services specific to a given application. These, and their
role in an inter-chain context, shall be introduced here.

Additionally, as [0X](https://www.0xproject.com/whitepaper/0x_white_paper.pdf)
has shown, it is possible to build general-usage *protocol services* with or
without an intrinsic revenue-stream, whose function is specifically to provide a
service to any given app, and whose function benefits either from code reuse, a
standards-based approach, collaborative efforts to maintain code, or minimising
blockchain bloat. When such services are monetised, their coins are referred to
as “protocol tokens” – a new and unique mode of value-capture and layer in the
emerging token ecosystem. For the Blocknet’s decentralized exchange, some such
services are required on this layer.

Speaking of layers, it is not unambiguous where protocol services might be
placed, whether in a blockchain and in an inter-blockchain context. In code and
in function, they are simply smart contracts, and so might be thought to exist
at the “application” or “process layer,”[^2] yet their function is explicitly
general-purpose and to support *other* smart contracts, and in some cases they
may supply services as fundamental as lower “system layer”[^3] protocols like a
blockchain’s consensus algorithm and its broadcasting system. In fact, with a
language of sufficient flexibility it is an open question whether any protocol
need exist at any particular layer. Token exchange is a case in point: two dapps
and their smart contracts may utilise a distinct ERC20 token native to each, and
leverage a decentralized exchange to interoperate with each other; thus the
latter would exist at a “lower” layer than the two smart contracts – but which
layer? Must one provide for the indefinite multiplication of layers as further
dependencies between contracts emerge, and the generality of some of their
functions increases? What would result from a circular or two-way dependency
between layers? Suffice to say that such considerations may motivate for a
hexagonal, non-hierarchical mentality when visualising software architecture.
What is important is the dependency-relations between components and services.
In some cases it is helpful to actively discourage hierarchical thinking, such
as we are doing with the hexagonal conceptual diagram being iteratively
developed here.

[^2]: cf. Mulesoft’s enterprise architecture-focused whitepaper, “[Best
practices for
microservices](https://www.mulesoft.com/lp/whitepaper/api/microservices-best-practices)”

[^3]: ibid.

In any case, to illustrate by way of example what a service node is, and to
document its design, the Blocknet’s decentralized exchange application requires
two additional services, which are delivered from the same component: the
decentralized exchange’s service node.

#### Service nodes for the decentralized exchange application

Decentralized exchange is in fact a complex operation, and is not just a simple
exchange of tokens. It comprises four core functions:

1.  capital deposits and withdrawals

2.  order broadcast

3.  order matching

4.  coin exchange

At present, several other projects are in the process of developing what are
being called “decentralized” exchanges. However, it appears that one or more of
the above functions are not being considered, because, in every observed case,
some variety of intermediary is designed for which centralizes one or more core
functions. (For a brief discussion on varieties of centralization that tend to
be marketed under the name of decentralization, see the section “**What does
inter-chain architecture look like?**“) As per the Blocknet’s **Design
objectives**, its goal is a thoroughgoingly decentralised and general purpose
implementation.

Now this is in fact already achieved in general in the preceding discussion:

-   Capital deposits and withdrawals are decentralized by virtue of the
    **Additional components** being traders’ nodes. “Deposits” are purely to
    traders’ own wallets, where at all times they may retain control over their
    private keys.

-   Order broadcast is decentralized through the **Service lookup** service,
    which is entirely peer-to-peer throughout.

-   Order matching is performed inside traders’ dapps, which are orchestrations
    of the **Core components** and one or another additional component.

-   Coin exchange is performed by the **Decentralized exchange** service.

However, order-related services are subject to specific attacks that need
addressing with as much seriousness as the problem, solved by Bitcoin, of how to
implement an electronic cash system that solves the Byzantine Generals’ problem.
Secondly, one of the design considerations in the token ecosystem is how to
[monetise a service](#monetisability), since in a decentralized ecosystem, if
business models are not cryptoeconomically sound, they are not sound at all.

##### Problem 1: order spam

Bitcoin’s broadcasting system is fast and [shows no signs of running short of
bandwidth](https://en.bitcoin.it/wiki/Scalability#Scalability_targets) in the
foreseeable future, and the Blocknet’s is like it. However, for Bitcoin’s
purposes, one is not required to employ quality-of-service techniques in
limiting what messages are sent and whether they are authentic, since its
[consensus algorithm](https://bitcoin.org/bitcoin.pdf) determines entry into
blocks, and the messages may thus be “dirty”. In the case of decentralized
exchange though, it is orders that are broadcast, and traders’ experience
depends on their being generally legitimate:

-   orders must bear upon an actual, spendable balance in their originating
    wallet

-   orders ought not be dust amounts, since they will not be tradable

-   orders ought not be cancellable without cost, or else a malicious actor may
    spam the order book with orders that are cancelled instead of trades being
    executed.

Furthermore, Bitcoin’s solution for transactions – a consensus algorithm for
entry into blocks – is not feasible for orders, for two reasons: firstly, it
would make the trading experience unworkably slow, and secondly, miners could
manipulate markets by frontrunning. A miner could watch for preferential orders,
and only mine it alongside its acceptance of the order, excluding all other
contenders. As such, orders must be available in “realtime,” and a different
means of providing – at a minimum – a generally low rate of invalid orders must
be found. The scenario is disanalogous to that of Bitcoin’s proof-of-work in
another respect, which is that what is at risk is not loss of coins, since the
**Decentralized exchange** service removes this risk, but only a risk of far
lower severity, mere quality of experience, which at worst could amount to a
denial-of-service attack.

##### Solution

We propose an additional component, a service node, which performs two
correlated functions, one between service nodes and the other to traders. The
latter is a [hashcash](http://www.hashcash.org/papers/hashcash.pdf)-style
antispam service, and the former is a supporting function, which constitutes the
“work” that service nodes perform in order to provide the antispam service.

###### Antispam service

The antispam service is as follows:

###### Business rules

Firstly, the order antispam measure shall be in the form of a tiny fee for
placing an order, making order spam an expensive practice, as demonstrated with
[hashcash](http://www.hashcash.org/papers/hashcash.pdf).

Secondly, service nodes shall receive the order fees, providing an incentive for
users to run and maintain service nodes.

Thirdly, in order to establish decreasing availability of Blocknet tokens on the
markets, and in so doing to provide a value source for Blocknet developers, to
run a service node shall require that it holds 5000 Blocknet tokens (“BLOCK”) in
an address for at least 40 confirmed blocks on the Blocknet’s blockchain.

Finally, service nodes shall be required to run continually nodes of whichever
tokens they wish to support the exchange of.

###### Protocol rules

1.  A trader node scans the Blocknet’s blockchain for addresses with ≥ 5000
    BLOCK ≥ 40 blocks deep.

    1.  *Note: the depth check is in order to prevent people from moving their
        5000 BLOCK around and registering more than 1 address as a service
        node.*

2.  If found, it checks the transaction’s OP_RETURN field for a list of the
    service’s supported tokens.

3.  Trader node compiles the results of these queries into a roster of service
    nodes.

    1.  Fields: address, amount, txBlockHeight, supportedCoins, coinAAddress,
        coinBAddress, etc., pubkey

    2.  *Note: this makes traders responsible for their own rosters,
        decentralizing the risk of a roster error.*

4.  Trader node chooses, at random, a service node from those in the roster
    supporting its preferred currency pair, and makes a service request over
    **service lookup** to check whether the service node is available.

    1.  *Note: this incentivizes service nodes to provide good uptime, or else
        they will not be used by traders.*

5.  The service responds with a signed message using its address containing 5000
    BLOCK.

    1.  If the service node responds, then trader node uses it to place orders.

    2.  If the service node does not respond or its response indicates some
        undesirable condition, the trader node queries a second service node as
        per step 4.

    3.  *Note: a signed response increases the difficulty of impersonation,
        because, barring replay attacks,*[^4] *it requires that the private key
        corresponding to the address is in the possession of a running node.*

        [^4]: Further enhancements may be made to avoid replay attacks, such as
        the OP_RETURN field of the 5000 BLOCK transaction containing not only a
        pubkey but also a

6.  Immediately prior to order broadcast, the trader node spends an antispam
    microfee to the service node’s address

    1.  *Note: at the time of placing an order, this transaction will be a
        0-conf transaction. This is believed suitable due to the low security
        requirements of reducing order spam.*

    2.  *Note: the antispam* fee is paid in one of the trading currencies, not
        in BLOCK. This has a major interoperability benefit, in that it enables
        dapps to place orders without needing any BLOCK. Secondly, it is
        sensible in principle, since a trade hasn’t happened yet, and so the
        Blocknet has not yet added value to the service.

7.  When placing the order, the trader node then copies the transaction details
    of the antispam fee into the xbcPendingTransaction call, sent over Xbridge.

8.  Other trader nodes verify the following before processing a trade’s
    [exchange transaction](#protocol-steps-1):

    1.  that the antispam fee is valid

    2.  that, in the mempool, the txId of the antispam fee is not *preceded* by
        a duplicate (doublespend prevention)

    3.  that, in the mempool or in the blockchain, the exchange transaction is
        not preceded by a different transaction using the same antispam fee

“Nothing at stake”? – why should we all pay fees voluntarily but arbitrarily?

service nodes and limits and double-spending fees
=================================================

synechist [2:09 PM]

\*Meta-payments and their context\*

Fees are payments-in-order-to-pay.

This means that the whole 0-conf scenario comes to bear on it too. Questions
like "what if a fee can be double-spent?" are necessary before any fee-based
system can be implemented for minimising double-spends, order spam, and order
book DOS attacks.

\*Here's my current take:\*

Service nodes exist to provide QoS in the form of the above measures, by
charging fees.

Service nodes don't handle funds, they just sit there proving they own 5000
BLOCK and expecting to be paid before people trade with each other directly.

At first glance, this might look crazy, since, well, why would I pay a service
node if I can just trade with my counterparty in exactly the same way if the
service node was excluded?

But then, later, you realise that an exchange is not just a coin exchange
protocol, but at least three other core features: coin exchange, capital
deposits, order broadcast, and order matching. You also realise that
double-spends, order spam (many fake orders), and order book DOS (accepting and
cancelling for free) can wreck the possibility of a workable \_exchange_.

\*Enter service nodes.\*

By paying a service node to submit an order and to accept an order (and by only
trading with people who do the same), you make it unworkably expensive for
malicious actors to try double spend, to DOS the order book, or to create order
spam. So we all voluntarily pay service nodes some tiny fees to use the
exchange, and in return we get good service.

\*Double-spending the fees?\*

But, you might ask, what would prevent a malicious actor from double-spending a
fee payment in order to:

\- create many fake orders (i.e. from empty addresses)

\- accept make orders and cancel immediately, thus clearing the order book
without any trades occurring

\- double-spend a coin exchange without incurring the cost of more than one tiny
fee

This is where I believe a "black-and-white" approach falls foul of its
limitations, and where a more penetrating look at the nature of the scenario is
required.

The black-and-white approach would be to notice that in order to avoid a fee
being double-spent, it would be necessary to wait at least 1 confirmation. But
this would delay the period of time between accepting an order and trading coins
by up to 10 minutes, which ruins the UX of a decentralized exchange. The
approach fails, so it has to be a 0-conf payment. But since this could be
double-spent, you'd need a further fee to prevent this happening. So you get a
fee-fee. And a fee-fee-fee, \_ad infinitum_. Which is of course ridiculous.

\*An analogy from the notion of a mathematical limit\*

What I believe is a more penetrating approach is to recognise that we are
approaching a limit. Limits tend to infinity, and computationally the way to
avoid them is to approximate and to arbitrarily halt computation there. The
reason this works is not because the mathematics is reasonable, it's because the
way limits model the real world is not accurate to the nth degree. In the real
world, you bump up against a wall; Achilles outruns the tortoise; in
mathematics, you get stuck in an unreal infinity forever and never hit the wall
or outrun the tortoise. So the trick is to find out what the "wall" is in the
real situation we're dealing with here, and to "renormalise" it.

\- cf. https://en.wikipedia.org/wiki/Renormalization

\- cf. https://en.wikipedia.org/wiki/Zeno%27s_paradoxes

Wikipedia

Renormalization

Renormalization is a collection of techniques in quantum field theory, the
statistical mechanics of fields, and the theory of self-similar geometric
structures, that are used to treat infinities arising in calculated quantities
by altering values of quantities to compensate for effects of their
self-interactions.

For example, a theory of the electron may begin by postulating a mass and
charge. However, in quantum field theory this electron is surrounded by a cloud
of possibilities of other virtual Show more… (46kB)

Wikipedia

Zeno's paradoxes

Zeno's paradoxes are a set of philosophical problems generally thought to have
been devised by Greek philosopher Zeno of Elea (ca. 490–430 BC) to support
Parmenides' doctrine that contrary to the evidence of one's senses, the belief
in plurality and change is mistaken, and in particular that motion is nothing
but an illusion. It is usually assumed, based on Plato's Parmenides (128a–d),
that Zeno took on the project of creating these paradoxes because other
philosophers had created paradoxes against Show more… (1MB)

(edited)

[2:09]

\*Solution\*

The limit we're approaching in a DX fee situation is sensed in the necessity of
only having one fee and not a fee-of-a-fee, etc. "Renormalisation" would thus be
a method of only needing to charge one fee.

The cause for the limit is byzantine consensus, that is, a way to know a fact
without trusting any one party's testimony.

The way out of a limit: to recall what we're modelling, outside of the theory
that led us to construe the situation as a limit, and thus a trap inside an
infinity.

What we're modelling: we're trying to figure out how to ensure a fee is paid,
and not double-spent.

It's clear from the above that this scenario requires going beyond the limit of
what byzantine consensus is capable of, since trying to solve it in terms of the
latter results in an infinite regress. Hence, a different way of terminating the
regress (at precisely one fee) is required.

This is where the magic of service nodes comes into the picture.

Since at any given point in time, the money supply is finite, they're a cluster
of finite size and thus knowable in total.

They're also stable entities with public IPs, and because they require 5000
BLOCK with \>40 confirmations, they are discoverable in advance (it's not
possible to hide a service node from the others).

In terms of message hops across nodes, it is temporally insignificant for them
to check the fee payments to the other service nodes.

Thus if a malicious attacker attempts to double-spend a fee, it is trivial for
service nodes to notice it and decline to sign further attempted fee payments.

Thus, the attacker will not be able to include valid fee txs hashes, that
feature a service node's signature, into her dx transactions.

As such, service nodes can quite happily sign fee payment txs, the hashes of
which can be used for one DX trade each, without requiring the fee transactions
to confirm even once.

List of costs to attackers:
===========================

By that time you've paid liquidity-taker fees on all of those orders.

\- loss number one

You've also sold the coins that you can't double-spend

\- loss number two

You've also paid the network fees on at least one chain

\- loss number three

And you end up with one or maybe two 0-confs which you \_might\_ succeed in
double-spending (its still hard), for some tiny amount.

On your "sending out a large amount..." point, for this to work it would be
required that some serious risk-taker accepts a 0-conf for a large amount.

-   Local (decentralized) deposits

-   Interchain peer lookup

-   Order broadcast

-   Order matching

-   Encrypted serverless chat messaging (incl. group)

-   Data transport

-   Service info request system (eventually, browser)

-   Transaction mutation resilience

-   Service fee collection

-   Service fee distribution

-   Service monetisation

-   Trade history (and all other coin-specific services)

 

### Auxiliary services

-   Order compilation into book

-   Order types

-   Trade history (off-chain)

-   Coin splitting?

    -   Change management

-   Transaction creation/co-ordination

-   Order aggregation-by-price

-   Order prioritisation-by-time

-   TradingView integration

-   Auto-config setup wizard

 

 

Project phases 
---------------

### Production MVP

-   monolithic client/node

    -   blockchain router

    -   xchat protocol

    -   service monetisation mechanism

    -   trade fee distribution mechanism

-   decentralized exchange dapp

    -   frontend UI

    -   market, limit, and stop orders

    -   order book

    -   order history

    -   my open orders

    -   TradingView charts integration

        -   uses each user's account API credentials

    -   Setup wizard: automatic wallet API and charting API configuration

    -   risk control (over number of confirmations acceptable)

        -   filters order book

        -   allows you to place orders sooner

        -   change handling:

            -   order accepted; change is returned

            -   change unspendable for x minutes

            -   goes into appropriate risk bracket

            -   order's risk bracket auto-updates with coin age

 

### Phase 2

-   modularise xbridgep2p

    -   blockchain router module

    -   xchat module

    -   coin exchange module

    -   decentralized exchange client

-   APIs for all modular components

-   support for data payload in exchange protocol

-   easy interoperability between exchange protocol and xchat transport protocol
    (controlled via your own Dapp)

 

### Phase 3

-   Support for further order types: trailing stop, OCO

-   Support for leaving orders in book after closing app (orders committed to
    blockchain)

 

### Phase 4

-   protocol enhancement: derivative market for swaps (p2p margin lending)

-   protocol enhancement: generic derivative markets

 Technical specification
========================

Message sequence
----------------

API reference
-------------

Pending specifications
----------------------

-   message sequence for the blockchain router

-   message sequence for XChat

Use-cases
=========

Infrastructure for a not-yet-existing ecosystem presents some difficulties to
the imagination. “What is this for?” is the single most common design-focused
question asked, and the correct answer is something like “anything that can
benefit from a token ecosystem” – which is most things. For a less abstract
answer, here is a short list of use-cases for the Blocknet:

###  Decentralized exchange

>   The decentralized exchange of crypto-tokens is in fact a core service of the
>   Blocknet, since it is necessary for the monetisation of any other service.

>   This, within an easy-to-use dapp UI, is also the Blocknet’s first consumer
>   product, since it fulfils a real need in the crypto-community for
>   decentralized trading technology.

>   The prevalence of hacks, fraud, failure, and theft from centralized crypto
>   exchanges has resulted in an alarming [1 in 16 Bitcoins being
>   stolen](http://blocknet.co/?p=265). A workable decentralized exchange will
>   thus provide a vital enabling function in the fledgling token ecosystem for
>   the safe, secure exchange of coins and tokens.

###  Blockchain router

>   Blockchain routing is also a core service of the Blocknet, since inter-chain
>   traffic must be routable to its intended destinations. That said, it is also
>   consumable as a valuable service, which any node may require in order to
>   either deliver or consume an inter-chain service. The Blocknet’s incipient
>   router, XBridge, currently delivers a free service, and this may remain so
>   for the indefinite future.

###  Inter-chain messaging

>   Whether used as a chat app or as a data transport, inter-chain messaging is
>   an indispensable service for the token ecosystem. As with decentralized
>   exchange and blockchain routing, this is a core Blocknet service, and it
>   goes by the name of “XChat.” It is end-to-end encrypted, peer-to-peer, and
>   may be used for the ultra-secure delivery of digital goods and messages. It
>   is currently a free service, and is (currently) packaged alongside the
>   blockchain router in XBridge.

1.  Mobile app exploiting multiple chains

    -   Mobile app has one an SPV node and its native token

    -   Mobile app consumes services, not other coins

    -   Services run Blocknet code, which includes SPV multiwallet

    -   App requests service, service generates “secret,” which is also a
        decryption key for the digital goods

    -   Service sends zk proof that the good are legitimate

    -   App creates deposit tx

    -   Service spends tx

    -   App receives secret and consumes service.

2.  Near-perfect coin mixer

    -   ZCash? clone a multiwallet, integrate xbridgep2p, auto-trade for Zcash
        and back to any other currency. Near-perfect mixing

3.  Decentralized marketplace app

    -   You'd want the following services: (a) customer reputation and info, (b)
        payment processing, (c) image storage, (d) item listings. Use a
        microservices architecture for the reasons given above, gaining the
        advantages of utilising multiple blockchains. Use one chain to store
        encrypted customer info (see the final item on this list), use the
        Blocknet's XBridge to accept payments in any cryptocurrency, store
        images on a server, and use a third chain and in-wallet code for the
        item listings and UX. The result: a scalable, composable set of services
        that are easier to bugfix, ungrade, or replace.

4.  Fuel-converter for Ethereum smart contracts

    -   The use of any Ethereum contract by supplying "gas" in other coins

5.  Truly decentralized stablecoin

    -   A stablecoin that maintains its peg by exploiting the fact that trade
        records on a dx are on-chain (checks trade records; burns/creates or
        freezes/unfreezes coins to maintain a precisely equivalent money supply)

6.  Self-sovereign ID and personal information manager

    -   a personal information service that records encrypted personal metadata
        on your chain and comes with a revocable permissioning system. Users
        thus acquire self-sovereignty over their personal information. From
        there, you can integrate to any site/app requiring sign-in, or users can
        voluntarily sell their metadata to advertisers for micropayments (sorry,
        Google Ads), or it can support passport/identity systems.

7.  Supply chain 2.0 solution

    -   supply chain 2.0 backbone. Parties all find themselves on different
        blockchains & need to interoperate. We're the network

8.  IoT infrastructure

    -   solve IoT security issues by exploiting blockchain crypto, then
        interoperate between 1000s of chains using the Blocknet.

9.  In-app ad service

    -   a mobile app that earns tokens for users by screening ads. Tokens then
        used to power inter-chain service consumption.

10. Decentralized p2p storage solution

    -   Basically Storj, monetized via inter-chain service delivery.

11. Permissionless ICO platform

    -   **Available today**

    -   *Anyone* can offer tokens on our decentralized exchange. No permission
        required.

 
