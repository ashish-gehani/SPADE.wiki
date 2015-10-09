Neo4j bundle allows users to connect to and visualize Neo4j graph databases. To begin, download [Neo4j 2.2.x](http://neo4j.com/download/other-releases/) for your operating system. (Note that the version of Neoclipse must correspond to the version of Neo4j used by **SPADE**.)

  1. Extract the tarball and edit file ```conf/neo4j-server.properties``` and set ```org.neo4j.server.database.location``` to the location of your Neo4j database.
  1. Run Neo4j server by running ```bin/neo4j start``` command.
  1. Navigate to ```http://localhost:7474``` in your browser.
  1. Login using default credentials (neo4j/neo4j). You will be asked to set a new password when you login for the first time.<p align='center'><img src='img/neo4j_web_firstscreen.png' /></p>
  1. A bar on the top asks your permission for sharing non‑sensitive data. Either select "Yes, I'm happy to help!" or "Sorry no, but good luck". The panel to issue queries to search the database is hidden behind this bar.
  1. Using the panel on the left, you can click on "VERTEX" and it will show a part of graph. You can load entire graph by using ```MATCH (n:VERTEX) RETURN n;``` query.<p align='center'><img src='img/neo4j_web_visualize.png' /></p>
