# SPEC - Guia de Estudo Reutilizavel

## 1. Objetivo
Criar um guia de estudo completo a partir da sua descricao do que foi estudado.

O guia final deve:
- consolidar o que voce estudou em linguagem clara;
- enriquecer o conteudo com pontos que voce nao citou, mas que sejam relevantes;
- ajudar fixacao com perguntas e desafios praticos;
- apoiar execucao em blocos curtos de foco (Pomodoro de 25 min).

## 2. Regras Gerais
- Escopo generico: serve para qualquer assunto de tecnologia ou desenvolvimento pessoal.
- Linguagem direta: frases curtas, blocos pequenos, listas objetivas.
- Sem cronograma semanal e sem estimativa de tempo por secao.
- Pode usar resumo longo quando isso evitar perda de informacao importante.
- Cada secao deve terminar com uma checagem simples de compreensao.

## 3. O Que Voce Precisa Informar (Entrada Minima)
Preencha este formulario antes de gerar o guia.

### 3.1 Campos obrigatorios
- Tema estudado:
- Objetivo do estudo (o que voce queria aprender):
- O que voce estudou de fato (topicos, conceitos, ferramentas):
- Fontes usadas (links, livros, videos, artigos):
- O que ficou confuso:
- O que pareceu mais importante:
- Como isso se conecta ao seu trabalho/projetos:

### 3.2 Campos opcionais (recomendado)
- Exemplo pratico que voce viu:
- Erro que voce cometeu ou quase cometeu:
- Termos novos que surgiram:
- Nivel atual no tema (iniciante/intermediario/avancado):
- Resultado esperado apos estudar o guia:

## 4. Regras de Enriquecimento (Obrigatorio)
Mesmo que voce nao informe, o guia final deve incluir:
- conceitos-base que sustentam o tema;
- boas praticas de mercado;
- erros comuns e como evitar;
- comparacoes entre abordagens (quando fizer sentido);
- aplicacoes praticas no mundo real;
- riscos e limitacoes tecnicas;
- criterio para saber se o aprendizado foi fixado.

## 5. Formato Obrigatorio do Guia Final (Saida)
Gerar o guia com esta ordem:

1. Contexto rapido do tema
2. Resumo consolidado do que foi estudado
3. Explicacao aprofundada dos conceitos-chave
4. Pontos complementares (o que faltou na descricao inicial)
5. Fluxo pratico do assunto
6. Sugestoes de imagens para pesquisa
7. Perguntas de fixacao
8. Desafios mao na massa
9. Checklist de estudo em blocos de 25 min
10. Criterios de concluido

## 6. Estrutura de Cada Secao do Guia
Para cada secao:
- Objetivo da secao (1 ou 2 linhas)
- Conteudo principal (claro e aplicavel)
- Exemplo rapido
- Erro comum
- Mini-check de fixacao (1 pergunta)

## 7. Fluxos Obrigatorios
Incluir pelo menos 2 fluxos no guia final.

### 7.1 Fluxo de aprendizado
```mermaid
flowchart TD
A[Descricao do que estudei] --> B[Resumo consolidado]
B --> C[Conceitos-chave]
C --> D[Complementos relevantes]
D --> E[Perguntas de fixacao]
E --> F[Desafios praticos]
F --> G[Revisao e criterio de concluido]
```

### 7.2 Fluxo de aplicacao tecnica
```mermaid
flowchart LR
I[Entrada de dados ou problema] --> P[Processamento/Modelagem]
P --> V[Validacao]
V --> D[Deploy ou entrega]
D --> M[Monitoramento e melhoria]
```

## 8. Blocos de Imagem (Pesquisar na Internet)
Para cada bloco, inserir uma imagem no guia com a busca sugerida.

- IMG-01 (visao geral): pesquisar por "architecture diagram <tema estudado>"
- IMG-02 (fluxo): pesquisar por "workflow <tema estudado> data pipeline"
- IMG-03 (comparacao): pesquisar por "<tecnica A> vs <tecnica B> diagram"
- IMG-04 (erro comum): pesquisar por "common mistakes <tema estudado>"

Regra:
- Sempre adicionar legenda com: "o que esta imagem explica" e "por que importa".

## 9. Perguntas de Fixacao (Obrigatorio)
Incluir 3 niveis.

### 9.1 Basico
- Definicao do conceito em palavras proprias
- Identificacao de componentes principais
- Diferenca entre dois termos parecidos

### 9.2 Intermediario
- Explicar trade-off de uma decisao tecnica
- Escolher abordagem para um cenario dado
- Identificar causa de um erro comum

### 9.3 Avancado
- Propor melhoria em arquitetura/processo
- Criticar uma solucao com base em risco e escalabilidade
- Conectar o tema a governanca, custo e qualidade

## 10. Desafios Mao na Massa (Obrigatorio)
Criar desafios praticos com saida verificavel.

### Desafio 1 - Reproducao guiada
- Objetivo: reproduzir um exemplo funcional do tema.
- Entregavel: artefato executavel (script, notebook, pipeline, prototipo).
- Criterio de pronto: executa sem erro e gera resultado esperado.

### Desafio 2 - Adaptacao ao contexto real
- Objetivo: adaptar o exemplo para um cenario proximo ao seu trabalho.
- Entregavel: versao adaptada + justificativa tecnica curta.
- Criterio de pronto: explica decisoes e limita limites/riscos.

### Desafio 3 - Evolucao com qualidade
- Objetivo: melhorar robustez, observabilidade ou performance.
- Entregavel: antes/depois com evidencia objetiva.
- Criterio de pronto: melhoria demonstrada por metrica simples.

## 11. Checklist de Estudo em Blocos de 25 Min
Usar este checklist no proprio guia:

- [ ] Bloco 1 (25 min): leitura ativa do resumo consolidado
- [ ] Bloco 2 (25 min): revisar conceitos-chave e anotar duvidas
- [ ] Bloco 3 (25 min): responder perguntas de fixacao sem consultar
- [ ] Bloco 4 (25 min): executar desafio pratico
- [ ] Bloco 5 (25 min): revisar erros, registrar aprendizado e proximo passo

Regra:
- Se travar, reduzir escopo do desafio em vez de parar o estudo.

## 12. Criterios de Concluido do Guia
O guia so sera considerado concluido quando:
- cobrir 100% dos topicos estudados na sua descricao;
- incluir pelo menos 3 complementos relevantes nao citados inicialmente;
- conter 2 fluxos visuais validos;
- conter 4 sugestoes de imagem com busca objetiva;
- incluir perguntas basico/intermediario/avancado;
- incluir 3 desafios com entregavel e criterio de pronto;
- incluir checklist de blocos de 25 min.

## 13. Template Rapido de Uso
Copie e preencha:

```md
Tema estudado:
Objetivo do estudo:
O que estudei:
Fontes usadas:
O que ficou confuso:
Pontos mais importantes:
Aplicacao no meu trabalho/projetos:
Exemplo pratico visto:
Erro comum observado:
Resultado que quero apos este guia:
```

## 14. Prompt Padrao para Gerar o Guia
Use este prompt com o formulario preenchido:

"Com base no SPEC de guia de estudo, transforme minha descricao em um guia completo. Mantenha linguagem direta, blocos curtos e foco em fixacao. Inclua complementos tecnicos que nao citei, 2 fluxos, 4 sugestoes de imagem com termos de busca, perguntas por nivel (basico/intermediario/avancado), 3 desafios mao na massa com criterio de pronto e checklist de estudo em blocos de 25 min."
