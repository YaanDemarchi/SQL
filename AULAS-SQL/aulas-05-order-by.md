Aula 05 — Ordenando informações com ORDER BY
Até agora aprendemos a consultar e filtrar informações. Agora vamos aprender a organizar os resultados de uma consulta.
1. O que é ORDER BY?
O comando ORDER BY permite ordenar os resultados de uma consulta.

Imagine que queremos visualizar os pacientes do mais novo para o mais velho.
SELECT *
FROM pacientes
ORDER BY idade ASC;


O que significa ASC?
- ASC = ordem crescente (do menor para o maior).
- DESC = ordem decrescente (do maior para o menor).
2. Exemplos práticos
Exemplo 1 — Pacientes mais velhos primeiro:
SELECT *
FROM pacientes
ORDER BY idade DESC;


Exemplo 2 — Pacientes mais novos primeiro:
SELECT *
FROM pacientes
ORDER BY idade ASC;


Exemplo 3 — Organizar pacientes por nome:
SELECT *
FROM pacientes
ORDER BY nome ASC;



Vamos praticar!
Imagine novamente nossa tabela:
nome	especie	idade
Luke	Cão	5
João	Gato	3
Mel	Cão	2
Nina	Gato	4
Thor	Cão	7

Desafio 01

Você precisa encontrar todos os pacientes e organizar a lista do mais velho para o mais novo.

Qual comando SQL devemos utilizar?

SELECT * FROM pacientes ORDER BY idade ASC;


SELECT * FROM pacientes ORDER BY idade DESC;


SELECT * FROM pacientes WHERE idade DESC;


Conferir resposta
Depois desse exercício, vamos aprender a combinar WHERE com ORDER BY, que é uma habilidade muito utilizada em consultas SQL reais.
