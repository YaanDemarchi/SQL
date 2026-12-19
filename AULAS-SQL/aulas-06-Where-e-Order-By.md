Vamos continuar! Hoje vamos avançar no SQL, mantendo nossa prática com o banco de dados fictício da clínica veterinária.

Na nossa trajetória, já estudamos:
- SELECT — selecionar informações.
- FROM — indicar a tabela.
- WHERE — filtrar registros.
- DISTINCT — buscar valores sem repetição.
- ORDER BY — organizar resultados.
- ASC e DESC — ordem crescente e decrescente.
- AND e OR — combinar condições.


Aula 06 — Combinando WHERE com ORDER BY
Essa combinação é muito utilizada em bancos de dados reais.

Imagine que temos nossa tabela pacientes:
id	nome	espécie	idade
1	Luke	Cão	5
2	João	Gato	3
3	Mel	Cão	2
4	Nina	Gato	7
5	Thor	Cão	4
Nosso objetivo: encontrar todos os pacientes com idade inferior a 6 anos e organizar os resultados do mais velho para o mais novo.

A consulta será:
SELECT *
FROM pacientes
WHERE idade < 6
ORDER BY idade DESC;


Entendendo a lógica
1. SELECT *: seleciona todas as colunas.
2. FROM pacientes: consulta nossa tabela.
3. WHERE idade < 6: filtra pacientes com menos de 6 anos.
4. ORDER BY idade DESC: organiza do mais velho para o mais novo.
