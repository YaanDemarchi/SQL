
Imagine que queremos encontrar somente os gatos com idade igual ou superior a 3 anos.

Qual consulta SQL você escreveria?

Dica: você precisará combinar duas condições utilizando AND.

Pode escrever seu código aqui na conversa! 🚀

SELECT*
from pacientes
where>=3 'Gato';

Lembre-se: precisamos verificar duas condições:
1. Idade maior ou igual a 3.
2. Espécie igual a Gato.
Para isso, utilizamos o AND.

SELECT *
FROM pacientes
WHERE idade >= 3
AND especie = 'Gato';
