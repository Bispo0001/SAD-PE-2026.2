
# M1 - Predição de Riscos

Este diretório reúne o artefato AS-IS do módulo **M1 - Predição de Riscos**,
responsável por representar o processo atual de identificação de estudantes
com risco de retenção ou evasão após o lançamento parcial de notas e faltas.

## Documento principal

- [`E05_M1_ Predição de Riscos_AS-IS.pdf`](./E05_M1_%20Predição%20de%20Riscos_AS-IS.pdf) -
  representação BPMN AS-IS do processo de predição de riscos.

## Objetivo

O documento representa como o risco dos estudantes é identificado no estado
atual, quais participantes estão envolvidos e quais são os principais pontos
de espera e decisão. O fluxo tem como referência os dados disponíveis após os
bimestres B1 e B2.

O objetivo é apoiar o levantamento dos pontos de dor e das informações que
ainda precisam ser incorporadas em uma solução automatizada ou padronizada.

## Fluxo geral AS-IS

1. O docente lança no sistema escolar as notas parciais e os registros de
   faltas.
2. O coordenador de curso baixa planilhas e relatórios de notas de forma
   fragmentada.
3. O coordenador cruza manualmente médias de disciplinas de exatas, faltas e
   históricos de retenção.
4. O processo aguarda a reunião bimestral ou a reunião de encerramento do ano.
5. Na reunião, o coordenador decide se o caso deve ser encerrado ou encaminhado.
6. Casos críticos são incluídos na pauta do Conselho de Classe para a etapa de
   priorização correspondente ao M2.

## Participantes

- Docente;
- Coordenador de Curso;
- Sistema Acadêmico;
- Conselho de Classe, identificado no fluxo como M2.

## Informações utilizadas

O processo atual utiliza, principalmente:

- notas parciais;
- registros de faltas;
- planilhas e relatórios fragmentados;
- médias de disciplinas de exatas;
- históricos de retenção dos estudantes.

## Decisões do fluxo

Após o cruzamento manual das informações, o fluxo aguarda uma reunião
bimestral ou do final do ano. A decisão registrada no processo é:

- **Não:** encerrar o fluxo;
- **Sim:** encaminhar o caso crítico à pauta do Conselho de Classe.

Não há uma regra formal ou uma saída automática apresentada no documento para
identificar previamente quais estudantes devem ser considerados críticos.

## Pontos de dor registrados

Principais lacunas e problemas evidenciados no modelo AS-IS:

- Não há alerta automático a partir das notas e faltas lançadas.
- Os relatórios são obtidos de forma fragmentada.
- O cruzamento de médias, faltas e históricos de retenção é manual.
- O fluxo aguarda a reunião bimestral ou o final do ano para avançar.
- A decisão sobre encaminhar ou encerrar casos não é representada por critérios
  formais no documento.
- Não há evidência de tratamento integrado ou em tempo próximo ao lançamento
  dos dados.

## Questões a validar

As seguintes informações exigem validação institucional:

- Quais dados efetivamente compõem o histórico de retenção utilizado.
- Quais médias e disciplinas são consideradas no cruzamento.
- Qual é o limiar formal para classificar um estudante como caso crítico.
- Como faltas, notas e histórico devem ser combinados para gerar um nível de
  risco.
- Se a análise é realizada individualmente por turma, curso ou campus.
- Qual é a frequência mínima para a atualização da predição.
- Como o resultado pode ser registrado e distribuído antes das reuniões.
- Quem valida os casos críticos antes do encaminhamento ao M2.
- Como casos identificados fora das reuniões bimestrais devem ser tratados.

## Relação com outros módulos

- **M1 - Predição de Riscos:** identifica estudantes que apresentam risco a
  partir de dados acadêmicos parciais.
- **M2 - Priorização:** recebe os casos críticos e organiza a prioridade de
  atendimento no processo seguinte.
- **M3 - Intervenção:** utiliza os casos priorizados para definir e acompanhar
  ações de apoio.
- **M4 - Painel:** consolida o acompanhamento e apresenta os resultados finais.

## Fonte do levantamento

O processo foi representado a partir do documento
[`E05_M1_ Predição de Riscos_AS-IS.pdf`](./E05_M1_%20Predição%20de%20Riscos_AS-IS.pdf).

Algumas regras e informações ainda não estão detalhadas no artefato, portanto
este README não substitui a validação dos responsáveis institucionais nem a
análise do fluxo original.
