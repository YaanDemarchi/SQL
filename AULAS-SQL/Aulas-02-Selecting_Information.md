Aula 2 — Selecionando informações

Até agora, usamos o SQL para fazer cálculos. Mas o verdadeiro objetivo é consultar informações armazenadas em um banco de dados.

Imagine que nossa clínica veterinária tenha uma tabela de pacientes:

Tabela: pacientes
id	nome	especie	idade
1	Luke	Cão	5
2	João	Gato	3
3	Mel	Cão	2
4	Nina	Gato	7
5	Thor	Cão	1

Esses dados são fictícios e serão nossa base de estudos.1. Como visualizar os dados?
Se quisermos consultar todos os dados dessa tabela, utilizamos:
SELECT * FROM pacientes;


Vamos entender cada parte:
- SELECT → quero consultar informações.
- * → quero todas as colunas.
- FROM → indica de onde os dados serão retirados.
- pacientes → nome da tabela que estamos consultando.
- ; → encerra o comando.
O asterisco (*) significa todas as colunas.

2. Vamos praticar
No Boot.dev, digite:
SELECT * FROM pacientes;


Porém, atenção: por enquanto, essa tabela pacientes existe apenas no nosso exemplo. Caso o Boot.dev não reconheça a tabela, é normal — ainda precisamos criá-la dentro do ambiente.

Então, vamos fazer nosso primeiro exercício de verdade.
Seu desafio
Execute este código:
SELECT 'Luke' AS nome, 'Cão' AS especie, 5 AS idade;


Ele deve retornar uma tabela com três colunas:
nome	especie	idade
Luke	Cão	5

Aqui estamos criando uma visualização com três informações, dando nome a cada coluna.

Quando executar, me diga o que apareceu. No próximo passo, vamos aprender a criar uma tabela de verdade no SQL com CREATE TABLE — aí começaremos a montar nosso banco de dados veterinário.
