<p align="center">
  <img width="400" height="400" src="https://raw.githubusercontent.com/kaiso/relmongo/master/docs/assets/images/logo.png">
</p>
<p align="center">
   <b>Java relationship-enabled domain model persistence framework for MongoDB</b>
</p><br>

***


## Presentation

RelMongo is a framework built in top of Spring Data MongoDB which allows to use associations between collection like Java Persistence API for relational databases. <br>

The framework enables the following features:
*  **@EnableRelMongo**
*  **@OneToOne**  to process 1..1 associations
*  **@OneToMany**  to process 1..N associations
*  **LAZY** and **EAGER** fetching method
*  Cascading **PERSIST** and **DELETE** methods
*  Bidirectional mapping using the `mappedBy`attribute

***

## Wiki contents
[Quick Start Guide](https://github.com/kaiso/relmongo/wiki/Quick-Start-Guide)<br/>
[Bidirectional mapping](https://github.com/kaiso/relmongo/wiki/Bidirectional-mapping)<br/>
[RelMongo cascading operations](https://github.com/kaiso/relmongo/wiki/RelMongo-Cascading)<br/>
[How it works](https://github.com/kaiso/relmongo/wiki/How-it-works)<br/>
[Compatibility matrix](https://github.com/kaiso/relmongo/wiki/Compatibility-Matrix)<br/>
[How to use aggregations and lookups to query RelMongo based objects](https://github.com/kaiso/relmongo/wiki/How-to-make-aggregations-with-lookups-to-make-joins-between-collections)<br/>
[Indexes automatic creation special considerations](https://github.com/kaiso/relmongo/wiki/Indexes-auto-creation-problem)<br/>
[Multiple MongoTemplate support](https://github.com/kaiso/relmongo/wiki/Multiple-MongoTemplate-support)