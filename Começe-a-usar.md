# Começe a usar

O Sistema é simples e ao mesmo tempo útil para uma jornada de trabalho bem planejada e organizada.

## Funções disponíveis 

O dashboard poderá ser utilizado em vários cenários, mas suas funções principais são:
* Lançamento de horas trabalhadas
* Gerenciamento de banco de horas
* Exportação de dados

O lançamento é feito indicando o tempo trabalhado em minutos, uma referência para sistemas externos como JIRA (issue_10), sendo que poderá ser re-utilizado esta referência em outros lançamentos, e por fim, deverá inserir uma descrição da tarefa realizada. 

Uma vez lançado, o dashboard irá calcular de acordo com horário de início configurado (padrão 8h am), quanto tempo já foi lançado e qual a hora de trabalho que foi o ultimo lançamento. Esta hora não é a hora de registro do lançamento, mas o resultado do cálculo da hora inicial mais o total de minutos já lançado resultando no horário final lançado. Esta informação irá te ajudar a saber quanto tempo ficou sem lançar desde a última tarefa lançada de acordo com a hora atual.

O banco de horas é outra função que pode ser utilizada. Poderá cadastrar a quantidade total de minutos que tem como banco de horas, tanto positivo quanto negativo. Contudo, é um banco manual, não tem nada automatizado ainda.

O sistema conta com exportação de dados via JSON. São exportados todos dados necessários para reconstruir todo o estado do sistema quando foi exportado, como por exemplo: hora de inicio do dia, todos lançamentos e o banco de horas.

## Requisitos
O sistema é simples e fácil de instalar e executar. Contudo, é necessário:
* Navegador web compatível com JS e HTML 5: navegadores testados: Firefox 95.01+, Chrome 97+
* Espaço em disco de 10MB: necessário para instalação

## Instalação e execução
O sistema pode ser instalado através do download do zip em [releases]() e descompactação do arquivo zip. Depois siga estas etapas:
* abra a pasta descompactada
* abra o arquivo index.html no navegador ou clique duas vezes sobre ele

Pronto, o sistema está rodando e pode ser utilizado

## Limitações
O sistema ainda não importa os dados através de uma UI. A importação de dados é manual, através da copia do json para um campo no localsotrage do navegador. 

## Versões
As versões lançadas serão disponibilidas neste [link](https://github.com/alexferreiradev/gerenciador_horas_trabalho/releases).

## TODO 

- Criar pagina Home para linkar com esta
- Criar pagina para funcoes disponiveis detalhadas
- Linkar readme com wiki
- Criar card - replan comece a usar com um exemplo simples de uso completo