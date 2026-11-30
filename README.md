# Saldo de Faltas

Uma ferramenta simples para acompanhar faltas por matéria e visualizar em quais dias e turnos ainda cabe faltar, considerando a grade semanal e o limite de cada disciplina.

## Como funciona

1. Escolha um dos modelos de turma disponíveis ou comece com uma grade vazia.
2. Confira e ajuste as matérias, os limites de faltas, a grade semanal e as aulas em dobradinha.
3. Informe quantas faltas já foram registradas em cada matéria.
4. Explore a semana por dia, turno ou tempo de aula. Selecione períodos para simular o impacto no saldo de cada matéria.
5. Opcionalmente, gere uma combinação de turnos que respeite os limites informados.

O cálculo considera **2 faltas por tempo de aula**. Uma aula em dobradinha ocupa dois tempos e, portanto, corresponde a 4 faltas. O saldo é controlado por matéria: faltar em um turno afeta todas as matérias programadas naquele período.

## Recursos

- Modelos iniciais para TI4A, TI2A e Direito DR4A, além da opção de montar uma grade do zero.
- Edição de matérias, limites, faltas já usadas, grade e aulas em dobradinha.
- Visualização por dia, turno e tempo de aula.
- Simulação interativa com indicadores de saldo e risco por matéria.
- Sugestão de combinação de turnos que cabe nos limites informados.
- Tema claro e escuro.
- Layout adaptável a celular e computador, com suporte a preferência por movimento reduzido.
- Salvamento local no navegador, sem conta ou envio dos dados para um servidor.

## Como executar

O projeto é uma página estática e não exige instalação de dependências ou etapa de build. Abra `index.html` em um navegador moderno. Para desenvolvimento, também é possível servir a pasta com qualquer servidor HTTP estático.

## Dados e privacidade

As informações são salvas no `localStorage` do navegador em uso. Elas não são sincronizadas entre dispositivos. Limpar os dados do site ou trocar de navegador pode apagá-las.

Os limites dos modelos são exemplos e podem estar desatualizados. Confira os números no seu controle oficial de frequência antes de tomar decisões. A ferramenta calcula um teto a partir dos dados informados; ela não sabe quantas aulas ainda acontecerão no semestre e não substitui o acompanhamento acadêmico oficial.

## Tecnologias

- HTML
- CSS
- JavaScript

## Licença

Nenhuma licença foi definida neste repositório até o momento.
