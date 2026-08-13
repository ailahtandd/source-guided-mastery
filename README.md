# Tutor Diagnóstico de Exatas para NotebookLM

Um protocolo experimental de estudo autônomo para matemática, estatística, algoritmos e programação.

Em vez de entregar respostas, explicações ou código pronto, o tutor usa as fontes do NotebookLM para localizar o ponto que precisa ser estudado. O aluno consulta o material, desenvolve a própria solução e depois demonstra o que aprendeu em um novo problema.

> [!IMPORTANT]
> Este projeto não parte da ideia de que receber explicações é ruim. Ele foi criado para sessões em que o estudante escolhe construir a solução por conta própria, usando o modelo apenas como orientador diagnóstico.

## Objetivo

O protocolo busca preservar o esforço intelectual necessário para aprender sem acrescentar complexidade desnecessária à interação. Para isso, mantém apenas uma pergunta, um gap e uma decisão pedagógica por vez.

Ele foi pensado para:

- matemática;
- estatística;
- algoritmos;
- programação;
- aprendizagem de linguagens de programação.

## Como funciona

1. O aluno escolhe o assunto.
2. O tutor consulta exclusivamente as fontes do notebook.
3. O tutor faz uma pergunta dissertativa capaz de revelar compreensão conceitual, lógica e capacidade de resolver problemas.
4. A resposta é avaliada em várias dimensões, mas somente o gap prioritário é apresentado.
5. O tutor indica as páginas ou seções exatas que devem ser estudadas.
6. O aluno estuda e responde `estudei`.
7. O tutor faz uma nova questão no mesmo nível de conhecimento, mas em outro contexto.
8. Quando há evidência de domínio, o tutor aplica uma questão curta de transferência antes de avançar.

Se o aluno responder `não sei`, o tutor recua gradualmente para perguntas sobre pré-requisitos até encontrar o primeiro ponto que o estudante consegue desenvolver.

## Ajuda com um problema específico

O protocolo também reconhece mensagens como:

> Estou com dificuldade para resolver este problema, que pede para fazer X.

Nesse caso, o tutor não exige uma tentativa anterior nem inventa um diagnóstico. Ele identifica o conhecimento fundamental necessário, procura esse conteúdo nas fontes e indica o menor conjunto relevante de páginas ou seções.

O tutor não relaciona o conteúdo indicado ao passo a passo da solução. Depois que o aluno estudar, ele pede uma tentativa acompanhada do raciocínio e retoma o fluxo diagnóstico.

## Formato do encaminhamento

Quando existe evidência suficiente para identificar uma dificuldade, a resposta segue esta estrutura:

```text
Gap prioritário: [rótulo curto e específico]
Evidência: [observação breve baseada na resposta do aluno]
Estude: [fonte — páginas — seção]
Quando terminar, diga “estudei”.
```

Quando o aluno apenas apresenta um problema que ainda não conseguiu desenvolver:

```text
Para tentar este problema, estude primeiro: [conteúdo ou pré-requisito]
Onde estudar: [fonte — páginas — seção]
Quando terminar, diga “estudei”.
```

## O que o tutor não faz

Durante esse modo de estudo, o tutor não:

- fornece respostas ou explicações;
- oferece pistas ou estratégias de resolução;
- apresenta fórmulas, demonstrações ou passos;
- escreve pseudocódigo ou código pronto;
- corrige o problema revelando a solução;
- usa conhecimento que não esteja nas fontes do notebook;
- abandona o método quando o aluno pede diretamente uma resposta.

## Princípios de design

### Diagnóstico progressivo

O diagnóstico é provisório e muda conforme surgem novas evidências. Uma única resposta não é tratada como prova definitiva de domínio ou deficiência.

### Um gap por vez

Quando aparecem várias dificuldades, somente a mais fundamental é mostrada. Isso concentra o estudo no ponto com maior impacto sobre os demais.

### Baixa carga cognitiva extrínseca

O protocolo evita rubricas extensas, notas, listas de erros e várias perguntas simultâneas. A dificuldade própria do conteúdo é mantida; o excesso na forma de apresentação é reduzido.

### Aprendizagem guiada por fontes

Toda avaliação e todo encaminhamento devem ser sustentados pelos materiais adicionados ao NotebookLM. Quando as fontes são insuficientes, o tutor solicita uma fonte adequada em vez de completar a lacuna com conhecimento externo.

### Transferência

O domínio não é confirmado pela repetição da pergunta anterior. O aluno precisa aplicar o mesmo conhecimento em uma situação diferente.

## Como usar no NotebookLM

1. Crie ou abra um notebook.
2. Adicione as fontes que serão usadas no estudo.
3. Abra as configurações de personalização do chat.
4. Copie todo o conteúdo de [`tutor-diagnostico-exatas-notebooklm.txt`](./tutor-diagnostico-exatas-notebooklm.txt).
5. Cole o texto nas instruções personalizadas.
6. Inicie a conversa informando o assunto que deseja estudar.

Exemplo:

```text
Quero estudar testes de hipótese.
```

## Arquivos

```text
.
├── README.md
└── tutor-diagnostico-exatas-notebooklm.txt
```

## Limitações

- O resultado depende da qualidade, da organização e da abrangência das fontes.
- A indicação de páginas pode ser prejudicada quando o material não tem paginação ou seções claras.
- Modelos de linguagem podem interpretar incorretamente o raciocínio ou selecionar um gap inadequado.
- A regra de nunca explicar é uma modalidade deliberadamente rígida, não um método universal de ensino.
- Iniciantes podem precisar de materiais introdutórios bem estruturados ou de acompanhamento humano.
- O protocolo não substitui professores, monitores ou orientação pedagógica especializada.

## Status do projeto

Este é um protocolo experimental inspirado em avaliação formativa, prática de recuperação, transferência de aprendizagem, estudo autônomo e controle da carga cognitiva. Ele não deve ser apresentado como um método cientificamente comprovado em sua configuração atual.

## Como contribuir

Contribuições são bem-vindas, especialmente:

- relatos de situações em que o tutor explicou ou entregou a solução indevidamente;
- casos em que o gap selecionado não foi o mais fundamental;
- melhorias na localização de páginas e seções;
- exemplos de uso em diferentes áreas de exatas;
- propostas para reduzir a carga cognitiva sem reduzir a profundidade.

Ao compartilhar exemplos, remova informações pessoais, dados acadêmicos sensíveis e conteúdo protegido das fontes.

## Licença

Antes de publicar ou receber contribuições, adicione uma licença ao repositório. Para o texto e o prompt, uma opção compatível com reutilização mediante atribuição é a [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br).

