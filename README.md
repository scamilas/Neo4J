# Neo4J
Desafio Neo4j

1. Criar constraints e índices
// Usuário
CREATE CONSTRAINT user_id_unique IF NOT EXISTS
FOR (u:User)
REQUIRE u.id IS UNIQUE;

// Filme
CREATE CONSTRAINT movie_id_unique IF NOT EXISTS
FOR (m:Movie)
REQUIRE m.id IS UNIQUE;

// Série
CREATE CONSTRAINT series_id_unique IF NOT EXISTS
FOR (s:Series)
REQUIRE s.id IS UNIQUE;

// Gênero
CREATE CONSTRAINT genre_name_unique IF NOT EXISTS
FOR (g:Genre)
REQUIRE g.name IS UNIQUE;

// Ator
CREATE CONSTRAINT actor_name_unique IF NOT EXISTS
FOR (a:Actor)
REQUIRE a.name IS UNIQUE;

// Diretor
CREATE CONSTRAINT director_name_unique IF NOT EXISTS
FOR (d:Director)
REQUIRE d.name IS UNIQUE;

2. Criar alguns nós de exemplo

// Usuários
CREATE (:User {id: 1, name: "Severina"});
CREATE (:User {id: 2, name: "João"});

// Filmes
CREATE (:Movie {id: 101, title: "Inception", year: 2010});
CREATE (:Movie {id: 102, title: "Interstellar", year: 2014});

// Séries
CREATE (:Series {id: 201, title: "Stranger Things", year: 2016});
CREATE (:Series {id: 202, title: "Dark", year: 2017});

// Gêneros
CREATE (:Genre {name: "Sci-Fi"});
CREATE (:Genre {name: "Drama"});
CREATE (:Genre {name: "Thriller"});

// Atores
CREATE (:Actor {name: "Leonardo DiCaprio"});
CREATE (:Actor {name: "Matthew McConaughey"});
CREATE (:Actor {name: "Millie Bobby Brown"});
CREATE (:Actor {name: "Louis Hofmann"});

// Diretores
CREATE (:Director {name: "Christopher Nolan"});
CREATE (:Director {name: "The Duffer Brothers"});
CREATE (:Director {name: "Baran bo Odar"});

3. Criar relacionamentos IN_GENRE

// Filmes em gêneros
MATCH (m:Movie {title: "Inception"}), (g:Genre {name: "Sci-Fi"})
CREATE (m)-[:IN_GENRE]->(g);

MATCH (m:Movie {title: "Inception"}), (g:Genre {name: "Thriller"})
CREATE (m)-[:IN_GENRE]->(g);

MATCH (m:Movie {title: "Interstellar"}), (g:Genre {name: "Sci-Fi"})
CREATE (m)-[:IN_GENRE]->(g);

MATCH (m:Movie {title: "Interstellar"}), (g:Genre {name: "Drama"})
CREATE (m)-[:IN_GENRE]->(g);

// Séries em gêneros
MATCH (s:Series {title: "Stranger Things"}), (g:Genre {name: "Sci-Fi"})
CREATE (s)-[:IN_GENRE]->(g);

MATCH (s:Series {title: "Stranger Things"}), (g:Genre {name: "Thriller"})
CREATE (s)-[:IN_GENRE]->(g);

MATCH (s:Series {title: "Dark"}), (g:Genre {name: "Sci-Fi"})
CREATE (s)-[:IN_GENRE]->(g);

MATCH (s:Series {title: "Dark"}), (g:Genre {name: "Drama"})
CREATE (s)-[:IN_GENRE]->(g);

4. Criar relacionamentos ACTED_IN

// Atores em filmes
MATCH (a:Actor {name: "Leonardo DiCaprio"}), (m:Movie {title: "Inception"})
CREATE (a)-[:ACTED_IN]->(m);

MATCH (a:Actor {name: "Matthew McConaughey"}), (m:Movie {title: "Interstellar"})
CREATE (a)-[:ACTED_IN]->(m);

// Atores em séries
MATCH (a:Actor {name: "Millie Bobby Brown"}), (s:Series {title: "Stranger Things"})
CREATE (a)-[:ACTED_IN]->(s);

MATCH (a:Actor {name: "Louis Hofmann"}), (s:Series {title: "Dark"})
CREATE (a)-[:ACTED_IN]->(s);

5. Criar relacionamentos DIRECTED

// Diretores de filmes
MATCH (d:Director {name: "Christopher Nolan"}), (m1:Movie {title: "Inception"}), (m2:Movie {title: "Interstellar"})
CREATE (d)-[:DIRECTED]->(m1),
       (d)-[:DIRECTED]->(m2);

// Diretores de séries
MATCH (d:Director {name: "The Duffer Brothers"}), (s:Series {title: "Stranger Things"})
CREATE (d)-[:DIRECTED]->(s);

MATCH (d:Director {name: "Baran bo Odar"}), (s:Series {title: "Dark"})
CREATE (d)-[:DIRECTED]->(s);

6. Criar relacionamentos WATCHED com propriedade rating

// Severina assistiu
MATCH (u:User {id: 1}), (m:Movie {title: "Inception"})
CREATE (u)-[:WATCHED {rating: 5}]->(m);

MATCH (u:User {id: 1}), (s:Series {title: "Dark"})
CREATE (u)-[:WATCHED {rating: 4.5}]->(s);

// João assistiu
MATCH (u:User {id: 2}), (m:Movie {title: "Interstellar"})
CREATE (u)-[:WATCHED {rating: 4.8}]->(m);

MATCH (u:User {id: 2}), (s:Series {title: "Stranger Things"})
CREATE (u)-[:WATCHED {rating: 4.2}]->(s);

7. Consulta rápida para ver o grafo

MATCH (u:User)-[r:WATCHED]->(c)
OPTIONAL MATCH (c)-[rg:IN_GENRE]->(g)
RETURN u, r, c, rg, g;
