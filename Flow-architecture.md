Architecture thoughts
=====================

Edward Tufte on Dashboards: "When thinking about dashboards, you should start by considering the intellectual problems that the displays are supposed to help with. The point of information displays is to assist thinking; therefore, ask first of all: What are the thinking tasks that the displays are supposed to help with?"

A data system answers questions based on information that was acquired in the past.
You answer questions on your data by running functions that take data as input.

A data system should manage:
- the storage and querying of data with a lifetime measured in years, 
- encompassing every version of the application to ever exist, 
- every hardware failure, 
- and every human mistake ever made.

###Definitions
* Information - is the general collection of knowledge relevant to your Data System. It is
synonymous with the colloquial usage of the word "data".
* Data - will refer to the information that can't be derived from anything else. Data serves as
the axioms from which everything else derives.
* Queries - are questions you ask of your data. For example, you query your financial
transaction history to determine your current bank account balance.
* Views - are information that has been derived from your base data. They are built to assist
with answering specific types of queries.

###Desired properties of a data system
* Robust and human fault-tolerant - immutable data, possibility of recomputation
* Low latency reads and updates - people expect changes to data to propagate immediately
* Scalable
* General - compute arbitrary views on datasets
* Extensible - adding a new view should be easy
* Allows ad hoc queries
* Minimal maintenance
* Debuggable

###Properties of data
* rawness: the data we care about are the facts, not the aggregates, which are views on data
* immutability / perpetuity: a fact has a time, and does not change: it is true forever

###Advantages of using immutable data
* simplicity: the dataset is a an ever-growing list of facts
* the dataset is queryable at any time in its history
* the data is human fault tolerant
* the data storage and query processing layers are separate
* simplicity: no need for index / update, only append.

###Desired datastore capabilities - based on Datomic
* immutability - only assert/retract facts, no update / delete
* transactionality -
* consistency - 

###What data do we have
* Open Aid: 70.000 projects = ~ 700.000 transactions
* RSR: 1000 projects, 1000 orgs, 3000 updates
* FLOW: 250.000 surveyInstances = ~5.000.000 facts

If we scale up by a factor of 10, we will have something like 50.000.000 "facts".
Our systems are more heavy in reads then in writing, so high scalability in writing is not necessary.

###Architecture
Combine simple systems that:
* transform
* move (queue)
* route
* record/remember
* display

As we would like to have the properties of immutability, transactionality, consistency, and also want to use open source tools, we might need a database layer that exposes an existing open source (mutable) database as an append-only, immutable datastore.

Possible candidates: HDFS, ???

###What do the FLOW tools do
* Capture - devices, web interfaces, external sources (IATI)
* Analyse - aggregate by properties, trends
* Delivery - dashboards, widgets, websites, reports, other export formats 


###Possible shared services
authentication, logging, workflow, storage, memory, API

### Sources and inspiration:
* [Big Data, Principles and best practices of scalable realtime data systems, by Nathan Marz](http://www.manning.com/marz/)