Marcadores

Continuação aula 02

Outros operadores importantes
Operador	Significado
=	Igual
>	Maior que
<	Menor que
>=	Maior ou igual
<=	Menor ou igual
<>	Diferente

Exemplo: queremos encontrar pacientes com mais de 4 anos.
SELECT *
FROM pacientes
WHERE idade > 4;


3. Agora é sua vez!
Vamos fazer nosso primeiro exercício.

Desafio 01: escreva uma consulta SQL que mostre somente os pacientes que tenham idade menor que 5 anos.

Imagine que queremos encontrar somente os gatos com idade igual ou superior a 3 anos.

Qual consulta SQL você escreveria?

Dica: você precisará combinar duas condições utilizando AND.

Pode escrever seu código aqui na conversa! 🚀

SELECT*
from pacientes
where>=3 'Gato';
Boa tentativa! Você acertou a ideia de utilizar o operador >=, mas precisamos ajustar a estrutura da consulta.

Lembre-se: precisamos verificar duas condições:
1. Idade maior ou igual a 3.
2. Espécie igual a Gato.
Para isso, utilizamos o AND.
Código corrigido
SELECT *
FROM pacientes
WHERE idade >= 3
AND especie = 'Gato';
Entendendo a lógica
- WHERE idade >= 3: seleciona pacientes com 3 anos ou mais.
- AND: exige que as duas condições sejam verdadeiras.
- especie = 'Gato': seleciona somente gatos.
Resultado esperado:
id	nome	especie	idade
2	João	Gato

  
