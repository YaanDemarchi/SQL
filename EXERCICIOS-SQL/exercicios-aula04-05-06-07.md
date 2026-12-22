Exercício prático 01
Vamos utilizar nossa tabela fictícia:
nome	especie	idade
Luke	Cão	5
João	Gato	3
Mel	Gato	2
Thor	Cão	8
Nina	Gato	6
Desafio: queremos encontrar todos os pacientes que sejam da espécie Gato E tenham idade inferior a 5 anos.

Qual consulta está correta?
A) SELECT * FROM pacientes WHERE especie = 'Gato' OR idade < 5;

B) SELECT * FROM pacientes WHERE especie = 'Gato' AND idade < 5;

C) SELECT * FROM pacientes AND especie = 'Gato' WHERE idade < 5;


Conferir respostaMuito bem! Resposta correta.
Exatamente! O AND exige que as duas condições sejam verdadeiras. Os resultados serão João e Mel.


Exercício 02 — Operador OR
Imagine que precisamos encontrar pacientes que sejam gatos OU tenham idade superior a 5 anos.

Qual operador devemos utilizar para permitir que pelo menos uma das condições seja verdadeira?
A) AND
B) OR
C) ORDER BY

Conferir respostaCorreto!
Isso mesmo! OR permite que pelo menos uma das condições seja verdadeira.
