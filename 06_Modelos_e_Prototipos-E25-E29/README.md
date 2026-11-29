# Modelos e Protótipos - E25 a E29

Esta pasta reúne as especificações de design e modelo dos quatro módulos do
SAD-PE (Sistema de Apoio à Decisão para Permanência e Êxito) do Campus Aracaju
do IFS. Cada documento descreve o modelo de decisão do módulo, a forma de
explicar seus resultados ao decisor, as regras de privacidade e as telas do
protótipo.

## Documentos

| Módulo | Documento | Decisor principal | Ciclo de atualização |
| --- | --- | --- | --- |
| M1 - Risco | [`M1_Especificacao_Design_Modelo_Risco_v0.1.pdf`](./M1_Especificacao_Design_Modelo_Risco_v0.1.pdf) | Coordenação do Curso Integrado, com a Equipe Pedagógica | Bimestral (perfil após a matrícula; B1 e B2) |
| M2 - Priorização | [`M2_Especificacao_Design_Modelo_Priorizacao_v0.1.pdf`](./M2_Especificacao_Design_Modelo_Priorizacao_v0.1.pdf) | Equipe do Setor Pedagógico | Semanal (urgência definida por bimestre) |
| M3 - Intervenção | [`M3_Especificacao_Design_Modelo_Intervencao_v0.1.pdf`](./M3_Especificacao_Design_Modelo_Intervencao_v0.1.pdf) | Setor Pedagógico, com a Coordenação do Curso | Bimestral, acompanhando o M1 |
| M4 - Painel Analítico | [`M4_Especificacao_Design_Modelo_Painel_v0.1.pdf`](./M4_Especificacao_Design_Modelo_Painel_v0.1.pdf) | Direção de Ensino, com a Coordenação do Curso | Bimestral, acompanhando o fechamento de B1 e B2 |

Todos os documentos estão em `v0.1` porque ainda estão em elaboração e possuem
pendências abertas, conforme o [guia de nomenclatura](../GUIA_NOMENCLATURA.md).

## Fluxo entre os módulos

1. **M1 - Risco** classifica cada estudante (alto, médio, baixo ou em
   observação) e indica os fatores determinantes.
2. **M2 - Priorização** ordena os estudantes em uma fila semanal de
   atendimento, com score e nível de urgência.
3. **M3 - Intervenção** sugere, para cada estudante, intervenções do catálogo
   com justificativa.
4. **M4 - Painel Analítico** agrega as saídas dos demais módulos em uma visão
   consolidada da permanência.

Em todos os módulos o sistema apoia a decisão, mas não a toma: a decisão final
é sempre da equipe responsável.

## M1 - Risco

O M1 antecipa o diagnóstico de risco de retenção e evasão, que hoje só aparece
no conselho de classe, quando as reprovações já comprometeram o ano letivo.

- **Entradas:** perfil socioeconômico de ingresso, notas parciais de B1 e B2
  (com foco em Matemática e Física), frequência parcial acumulada, trajetória
  escolar (série, repetência, retenções e dependências) e forma de ingresso.
- **Modelo:** regressão logística ou árvore de decisão, treinada nas coortes
  encerradas do IFS Aracaju.
- **Saída:** classe de risco e fatores determinantes, enviados ao M2.
- **Explicação em três níveis:** sinal principal na tabela, alerta narrativo
  no topo da lista e gráfico de contribuição dos fatores no prontuário
  individual.
- **Estados especiais:** "Em observação" para sinais de baixa certeza e
  "B1 parcial" quando ainda não há notas fechadas.
- **Telas:** painel de distribuição de risco, filtros de exploração, grade de
  diagnóstico e prontuário individual.
- **Privacidade:** dados socioeconômicos ficam ocultos na tabela principal e
  aparecem apenas no prontuário individual.

## M2 - Priorização

O M2 substitui a ordem de chegada e o encaixe na agenda por uma fila semanal
ordenada e explicada. Ele aplica regras parametrizáveis e não treina modelo
preditivo.

- **Cálculo da fila:** consolidação dos dados no início da semana, score por
  estudante, faixa de topo para frequência parcial abaixo de 80%, nível de
  urgência por bimestre e desempate por menor frequência, mais disciplinas
  abaixo de 6,0 e repetência na série atual.
- **Capacidade e restrições:** quando informadas, marcam o corte da fila e
  filtram as intervenções compatíveis. Hoje a capacidade é indefinida e a
  equipe decide quantos estudantes atende por semana.
- **Exceções:** sem registro de atendimentos, o critério "intervenções
  anteriores" fica inativo e os pesos são redistribuídos. Casos não
  selecionados permanecem na fila.
- **Explicação em três níveis:** síntese na fila, fatores considerados no caso
  e link "Entender os critérios".
- **Telas:** seção provisória com nove componentes propostos, pois as capturas
  do protótipo no Figma ainda não foram anexadas.
- **Indicadores propostos:** estudantes na fila, casos atendidos na semana,
  tempo em fila, contatos pendentes e faixa de topo.
- **Privacidade:** o professor registra o relato do caso, mas não vê o score
  nem o fator de vulnerabilidade.

## M3 - Intervenção

O M3 recebe do M1 a classe de risco e do M2 a posição na fila e aplica regras
de decisão (DMN) sobre o catálogo de 11 intervenções confirmadas no campus.

- **Catálogo:** INT-01 a INT-11, como recuperação paralela, monitoria,
  nivelamento em Matemática e Física, plano de estudos, contato com a família,
  encaminhamentos à assistência estudantil, ao atendimento psicossocial e ao
  núcleo de necessidades específicas, e mentoria por pares.
- **Regras:** R1 a R11, uma por intervenção, com gatilhos vindos da Ficha 2 e
  limites numéricos parametrizáveis.
- **Política de acerto:** várias regras podem disparar ao mesmo tempo. O
  módulo retorna todas as intervenções aplicáveis, ordenadas pela aderência ao
  fator de maior peso do M1.
- **Exceções:** sem gatilho, o estudante segue em monitoramento; em
  observação, só ações leves; no B1 parcial, as regras que dependem de nota
  ficam inativas; nunca é sugerida intervenção fora do catálogo.
- **Explicação em três níveis:** intervenção e gatilho na linha do estudante,
  justificativa narrativa e detalhe da regra acionada no prontuário.
- **Tela:** "Um plano para seguir em frente", com cabeçalho do estudante,
  sinais de atenção, plano de acompanhamento, histórico do cuidado, rede de
  apoio, próxima revisão e registro de acompanhamento.
- **Lacunas do protótipo:** falta o bloco "Intervenções sugeridas", com as
  ações Aceitar, Ajustar e Descartar e o vínculo com o ID do catálogo.
- **Privacidade:** as intervenções sensíveis (INT-08, INT-09 e INT-10)
  aparecem apenas como sugestão de encaminhamento, sem expor a situação do
  estudante.

## M4 - Painel Analítico

O M4 consolida em um painel as visões que hoje ficam isoladas em cada módulo,
para que a Direção de Ensino e as coordenações acompanhem riscos, intervenções
e frequência por curso, série e período.

- **Modelo:** esquema em estrela e cubo OLAP, com fatos de risco,
  assiduidade, intervenção e priorização e dimensões de estudante, curso,
  tempo e responsável.
- **Indicadores:** total de estudantes, distribuição por classe de risco,
  intervenções em andamento, sucesso das intervenções (ainda sem definição) e
  frequência média.
- **Explicação em três níveis:** síntese nos cards, gráficos clicáveis e link
  "Entender os critérios", que leva à lista filtrada e ao plano do estudante.
- **Telas:** Visão Geral do Observatório de Permanência, com cabeçalho de
  contexto, cards, distribuição do risco, cuidado por curso, trajetórias ao
  longo do semestre e a lista "Uma escuta para hoje".
- **Rede de apoio:** profissionais que atuam no plano de cada estudante,
  formada pelos responsáveis das ações, com histórico de data, hora e autor.
- **Privacidade:** grupos pequenos devem ser agrupados ou ocultados, e a
  exportação não deve incluir dados nominais sem perfil autorizado.
- **Equipe:** João Batista (processos), Vinicius Oliveira (dados e modelo
  OLAP) e Vinicius Napoli (UX e protótipo).

## Pendências comuns

- Definir os pesos, limites e faixas que hoje são apenas parâmetros (nota,
  frequência, número de disciplinas, urgência por bimestre).
- Definir a capacidade e as restrições de atendimento (vagas, horário, turno e
  transporte), ainda não informadas pelo campus.
- Definir os perfis de acesso e a regra de grupos pequenos com a Guilda de
  Dados e o especialista em ética e LGPD.
- Padronizar os rótulos de período em bimestre (B1, B2).
- Substituir o ambiente demonstrativo ("Campus Horizonte" e matrículas DEMO)
  pelo Campus Aracaju na implementação final.
- Validar as entradas e saídas de cada módulo com o diagrama ER único da
  Guilda de Dados.

## Observação sobre a numeração dos módulos

A numeração final do projeto é **M1 Risco, M2 Priorização, M3 Intervenção e
M4 Painel**. As quatro especificações desta pasta seguem essa numeração.

Antes, as especificações do M2 e do M4 ainda usavam a numeração antiga, em que
a Intervenção era o M2 e a Priorização era o M3. Essas referências foram
corrigidas nos PDFs, sem outras alterações de conteúdo.

Fora desta pasta, o Catálogo de Intervenções e os documentos E05 e E06 ainda
usam a numeração antiga, como registra a especificação do M3. Esses materiais
devem ser atualizados antes da entrega final.
