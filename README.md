# README #

Neo4j example container for testing.  

To connect: http://localhost:7474/browser/

### Launch movie-graph guide

`
:play movie-graph
`


### Launch training exercises

`
:play 4.0-intro-neo4j-exercises
`

`
:play 4.0-neo4j-modeling-exercises
`

`
:play 4.0-query-tuning-exercises
`

### Cypher Query get all nodes

`
match (n) return n
`

### Docker commands
`
docker-compose up -d
`

`
docker-compose down
`

## Docs
[Setup Guide](https://neo4j.com/docs/operations-manual/current/docker/introduction/)

[Mounting volumnes](https://neo4j.com/docs/operations-manual/current/docker/mounting-volumes/)