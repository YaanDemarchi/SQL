Aula 07 — Operadores AND e OR no SQL
1. Operador AND
O AND significa E.

Ele é utilizado quando queremos que duas ou mais condições sejam verdadeiras simultaneamente.

Imagine que queremos encontrar pacientes que sejam gatos e tenham menos de 5 anos.
SELECT *
FROM pacientes
WHERE especie = 'Gato'
AND idade < 5;


O SQL vai procurar pacientes que atendam às duas condições:
- Sejam da espécie Gato.
- Tenham menos de 5 anos.
2. Operador OR
O OR significa OU.

Ele é utilizado quando queremos encontrar registros que atendam a pelo menos uma das condições.

Exemplo: queremos encontrar pacientes que sejam gatos ou tenham mais de 5 anos.
SELECT *
FROM pacientes
WHERE especie = 'Gato'
OR idade > 5;


Nesse caso, basta atender a uma das condições para aparecer no resultado.
3. Comparando AND e OR
Operador	Significado	Resultado
AND	E	Todas as condições
OR	OU	Pelo menos uma condição
Exercício prático 01
Vamos utilizar nossa tabela fictícia:
nome	especie	idade
Luke	Cão	5
João	Gato	3
Mel	Gato	2
Thor	Cão	8
Nina	Gato	6
