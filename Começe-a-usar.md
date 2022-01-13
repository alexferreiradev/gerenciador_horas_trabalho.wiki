# Começe a usar

O Sistema é simples e ao mesmo tempo útil para uma jornada de trabalho bem planejada e organizada.

## Funções disponíveis 

O dashboard poderá ser utilizado em vários cenários, mas suas funções principais são:
* Lançamento de horas trabalhadas
* Gerenciamento de banco de horas
* Exportação de dados

O lançamento é feito indicando o tempo trabalhado em minutos, uma referência para sistemas externos como JIRA (issue_10), sendo que poderá ser re-utilizado esta referência em outros lançamentos, e por fim, deverá inserir uma descrição da tarefa realizada. 

Uma vez lançado, o dashboard irá calcular de acordo com horário de início configurado (padrão 8h am), quanto tempo já foi lançado e qual a hora de trabalho que foi o ultimo lançamento. Esta hora não é a hora de registro do lançamento, mas o resultado do cálculo da hora inicial mais o total de minutos já lançado resultando no horário final lançado. Esta informação irá te ajudar a saber quanto tempo ficou sem lançar desde a última tarefa lançada de acordo com a hora atual.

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

## Sessoes
- Começe a usar
-- qual problema resolve
-- porq utilizar 
-- Quem pode utilizar
-- INstalacao
-- Execução
-- Requisitos
- Como usar 
- Funções disponiveis
-- Organização de tempo por contabilização simples
-- Lançamento de tempos trabalhados
-- Dashboard de métricas uteis para planejamentos e novos lançamentos
-- Banco de horas manual
-- Exportação de dados em JSON
-- Layout dark
- Releases notes
- Como contribuir
-- Envie um PR ou um e-mail
- Exportação de dados
-- Como fazer
-- Descricao de botao
-- qual formato salvo e nome de arquivo
-- quando exportar 
- Importaçao de dados
-- limitação da versao atual
-- Campos a serem importados
-- Descricao de como importar no navegador
- Atualização de versao
-- Como migrar para novas versoes

## TODO 

- ~~Planejar sessoes~~
- Escrever sessoes
- Planejar paginas auxiliares