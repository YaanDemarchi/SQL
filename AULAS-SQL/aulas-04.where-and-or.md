Aula 04 — Filtros com WHERE, AND e OR

1. Relembrando o WHERE
O WHERE permite buscar registros que atendam a uma determinada condição.

Imagine nossa tabela fictícia:

Tabela: pacientes
nome	especie	idade
Luke	Cão	5
João	Gato	3
Mel	Cão	2
Nina	Gato	4
Thor	Cão	7

Se quisermos encontrar pacientes com menos de 5 anos:
SELECT *
FROM pacientes
WHERE idade < 5;


2. Utilizando AND
O AND significa E.

Ele permite combinar duas condições. As duas precisam ser verdadeiras.

Exemplo: queremos encontrar gatos com idade igual ou superior a 3 anos.
SELECT *
FROM pacientes
WHERE especie = 'Gato'
AND idade >= 3;


Resultado esperado:
nome	especie	idade
João	Gato	3
Nina	Gato	4

3. Utilizando OR
O OR significa OU.

Basta uma das condições ser verdadeira.

Exemplo: queremos encontrar pacientes que sejam gatos OU tenham menos de 3 anos.
SELECT *
FROM pacientes
WHERE especie = 'Gato'
OR idade < 3;



Hora de praticar!
Vamos fazer um pequeno desafio para fixar o conteúdo.

Desafio 01

Imagine que você precisa localizar todos os pacientes que sejam cães e tenham menos de 6 anos.

Qual seria o comando SQL correto?
Escolha a alternativa correta:

SELECT * FROM pacientes WHERE especie = 'Cão' AND idade < 6;


SELECT pacientes WHERE especie = 'Cão' OR idade < 6;


SELECT * FROM pacientes AND idade < 6;


Conferir respostaMuito bem!
Você acertou! O AND combina as duas condições e o WHERE realiza o filtro.
