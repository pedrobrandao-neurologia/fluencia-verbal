# Fluência Verbal — Semântica & Fonêmica

Instrumento **digital, autoaplicável e guiado por voz** para triagem de **fluência verbal**
(semântica e fonêmica). Roda inteiramente no navegador, em um único arquivo
(`index.html`), sem servidor, sem instalação e sem dependências externas.

> ⚠️ **Não é um teste diagnóstico.** É uma ferramenta de **rastreio** com contagem
> automática por reconhecimento de voz, sujeita a imprecisões. As transcrições e a
> pontuação devem ser sempre revisadas por um profissional. A interpretação depende de
> normas de referência (idade e escolaridade).

---

## Índice

- [O que o teste avalia](#o-que-o-teste-avalia)
- [Como executar](#como-executar)
- [Fluxo de aplicação](#fluxo-de-aplicação)
- [Mecanismo de reconhecimento e pontuação](#mecanismo-de-reconhecimento-e-pontuação)
  - [1. Captura de voz](#1-captura-de-voz-web-speech-api)
  - [2. Normalização](#2-normalização-do-texto)
  - [3. Fluência semântica](#3-pontuação-da-fluência-semântica-animais--frutas)
  - [4. Fluência fonêmica](#4-pontuação-da-fluência-fonêmica-f-a-s)
  - [5. Contagem ao vivo](#5-contagem-ao-vivo)
- [Compatibilidade entre plataformas](#compatibilidade-entre-plataformas)
- [Privacidade dos dados](#privacidade-dos-dados)
- [Interpretação e pontos de corte](#interpretação-e-pontos-de-corte)
- [Exportação de resultados](#exportação-de-resultados)
- [Limitações conhecidas](#limitações-conhecidas)
- [Estrutura do projeto](#estrutura-do-projeto)

---

## O que o teste avalia

A fluência verbal mede a capacidade de **evocar palavras** dentro de um critério e de um
tempo limitado (60 segundos por tarefa). É sensível a funções executivas, linguagem,
velocidade de processamento e memória semântica. São aplicadas até **5 tarefas**, todas
selecionáveis/desmarcáveis antes de iniciar:

| Tipo | Tarefa | Critério | Tempo |
|------|--------|----------|-------|
| **Semântica** | Animais | Dizer o maior número de nomes de animais | 60 s |
| **Semântica** | Frutas | Dizer o maior número de nomes de frutas | 60 s |
| **Fonêmica** | Letra **F** | Palavras que começam com F (sem nomes próprios/números) | 60 s |
| **Fonêmica** | Letra **A** | Palavras que começam com A | 60 s |
| **Fonêmica** | Letra **S** | Palavras que começam com S | 60 s |

As três letras **F-A-S** correspondem ao paradigma clássico de fluência fonêmica.

---

## Como executar

Por ser um arquivo único e estático, há três formas de usar:

**1. Localmente** — basta abrir `index.html` em um navegador compatível
(Chrome, Edge ou Safari recente). Para que o microfone seja liberado, o navegador
exige um contexto seguro: use `https://` **ou** `localhost`. Abrir via `file://`
funciona para o modo digitado, mas alguns navegadores bloqueiam o microfone.

Para servir em `localhost`:

```bash
# Python 3
python3 -m http.server 8000
# depois acesse http://localhost:8000
```

**2. GitHub Pages** — em *Settings → Pages*, publique a branch `main` (raiz).
O teste ficará disponível em `https://<usuário>.github.io/fluencia-verbal/`,
já em HTTPS (microfone liberado).

**3. Instalável (PWA)** — a página registra um *manifest* dinâmico; no celular é
possível "Adicionar à tela de início" e usar como um aplicativo em tela cheia.

Nenhum passo de *build* é necessário — não há `npm install`, bundlers ou frameworks.

---

## Fluxo de aplicação

1. **Introdução** → orientação geral e teste de som.
2. **Participante** → escolaridade (ajusta o ponto de corte), idade e identificação
   (opcionais). Todos os dados ficam **apenas no aparelho**.
3. **Seleção de tarefas** → marque/desmarque quais das 5 tarefas serão aplicadas.
4. **Microfone** → liberação da permissão (ou escolha do modo digitado).
5. **Execução** → para cada tarefa:
   - a instrução é **falada em voz alta** (síntese de voz);
   - ao tocar em **Começar**, o microfone é armado e um **bipe** marca o início do minuto;
   - um **anel de contagem regressiva** mostra o tempo e o contador exibe os itens
     reconhecidos **ao vivo**;
   - ao fim de 60 s, um bipe encerra a tarefa e o app **avança sozinho**.
6. **Relatório** → pontuação por tarefa, situação frente ao corte, perseverações,
   variações e intrusões, com exportação em PDF/JSON/CSV.

---

## Mecanismo de reconhecimento e pontuação

Esta é a parte central do instrumento. O objetivo é **classificar e pontuar
adequadamente** as palavras ditas pelo paciente, de forma robusta a erros de
reconhecimento e a variações regionais.

### 1. Captura de voz (Web Speech API)

O reconhecimento usa a **Web Speech API** do navegador (`SpeechRecognition` /
`webkitSpeechRecognition`), configurada para português do Brasil (`pt-BR`), em modo
**contínuo** e com **resultados intermediários** (para a contagem ao vivo).

Pontos de robustez implementados:

- **Ativação dentro do gesto do usuário:** em iOS/Safari, o reconhecimento só é aceito
  se iniciado de forma **síncrona** no toque de "Começar". O app arma o microfone nesse
  exato momento e só então inicia o cronômetro.
- **Descarte do aviso sonoro:** o comando falado "Pode começar!" usa palavras neutras
  (não pontuáveis) e a transcrição é **zerada no bipe**, de modo que nem o aviso nem
  um eventual eco do alto-falante entram na contagem. O minuto válido começa no bipe.
- **Reinício automático:** navegadores encerram a escuta após pausas; o app a
  reinicia sozinha enquanto a tarefa estiver ativa.
- **Tolerância a falhas de rede:** o serviço de transcrição é executado na nuvem do
  navegador; se ele ficar indisponível, o app tolera algumas falhas e, se persistir,
  cai automaticamente para o **modo digitado**.

### 2. Normalização do texto

Antes de qualquer comparação, cada trecho reconhecido é normalizado:

- convertido para minúsculas;
- **acentos removidos** (`ção → cao`, `maçã → maca`) para tolerar variações de grafia;
- pontuação trocada por espaços; espaços múltiplos colapsados.

Isso garante que "Leão", "leao" e "leão," sejam tratados como a mesma palavra.

### 3. Pontuação da fluência semântica (animais / frutas)

Cada categoria tem um **léxico de referência** interno (centenas de animais e frutas,
incluindo variações regionais brasileiras) e um **mapa de canonização** de sinônimos.
O texto normalizado é percorrido com **casamento guloso da maior expressão primeiro**
(trigrama → bigrama → unigrama):

```
"cavalo marinho"  →  reconhece "cavalo-marinho" (1 item) e CONSOME as duas palavras
                     → não conta "cavalo" de novo (evita dupla contagem)
"lobo guará"      →  1 item (não "lobo" + "lobo-guará")
"estrela do mar"  →  1 item
```

Regras aplicadas na contagem:

- **Canonização de sinônimos** — variações que designam o mesmo conceito somam **um só
  ponto**: `cão / cadela / cachorrinho → cachorro`; `égua / potro → cavalo`;
  `ananás → abacaxi`. A pontuação é o número de **conceitos únicos** evocados.
- **Perseverações** — repetir o mesmo animal/fruta (inclusive por sinônimo, ex.
  "cachorro" e "cão") **não soma ponto** e é contabilizado à parte, para revisão clínica.
- **Correspondência aproximada (*fuzzy*)** — pequenos erros de reconhecimento são
  tolerados por distância de edição (Levenshtein). Ex.: `cachoro → cachorro`,
  `elefant → elefante`. O limite de tolerância cresce com o tamanho da palavra, para
  não gerar falsos positivos em palavras curtas.
- **Intrusões** — palavras que não pertencem à categoria e não são palavras vazias
  (artigos, muletas de linguagem, números) são listadas separadamente, sem afetar a
  pontuação, para conferência.

**Saída por tarefa:** `pontuação` (conceitos únicos), `itens encontrados`,
`perseverações` e `intrusões`.

### 4. Pontuação da fluência fonêmica (F, A, S)

Para as letras, cada palavra do texto normalizado é avaliada individualmente e **conta**
se, e somente se:

- **começa com a letra-alvo** (após a normalização — `árvore → arvore` vale para A);
- tem ao menos 2 caracteres;
- **não** é um número;
- **não** é uma palavra vazia/muleta de linguagem (lista de *stopwords*).

Tratamentos adicionais:

- **Perseverações** — repetições **exatas** da mesma palavra são descartadas da
  pontuação e listadas à parte.
- **Variações da mesma raiz** — flexões próximas (ex.: `fruta / frutas`) são
  **sinalizadas para revisão**, mas **não** são removidas automaticamente: a decisão de
  contá-las como itens distintos cabe ao avaliador, conforme sua norma. A pontuação
  bruta preserva todas as palavras únicas.
- Quando F, A e S são aplicadas juntas, o relatório mostra também o **total F-A-S**.

### 5. Contagem ao vivo

Durante o minuto, a cada atualização da transcrição o app **re-executa a pontuação
completa** sobre todo o texto acumulado e atualiza o contador "Reconhecidos". Isso dá
retorno imediato ao avaliador sem alterar a lógica final — a pontuação exibida ao vivo é
exatamente a mesma calculada no encerramento.

---

## Compatibilidade entre plataformas

| Navegador / SO | Reconhecimento de voz | Observações |
|----------------|:---------------------:|-------------|
| **Chrome** (Android/Windows/macOS/Linux) | ✅ | Melhor experiência. |
| **Edge** (Windows/macOS) | ✅ | Baseado em Chromium. |
| **Safari** (iOS/iPadOS/macOS recentes) | ✅ | Requer o start no gesto do usuário (já tratado). |
| **Firefox** | ❌ | Sem Web Speech API → cai para **modo digitado**. |

**Degradação graciosa:** onde a voz não estiver disponível (navegador incompatível,
permissão negada ou serviço de rede fora do ar), o teste **não trava** — surge um campo
de texto onde o avaliador digita as respostas, e **toda a lógica de pontuação é idêntica**
à do modo por voz. A troca para o modo digitado acontece automaticamente, inclusive se a
voz falhar **no meio** de uma tarefa.

Outros cuidados multiplataforma já embutidos:

- **Áudio confiável:** o contexto de áudio e a síntese de voz são "acordados" dentro de
  cliques (muitos navegadores os iniciam suspensos até um gesto).
- **Tela sempre acesa:** usa *Wake Lock* quando disponível, reativando ao voltar o foco.
- **Área segura e responsivo:** layout adaptado a celulares, com respeito às margens de
  telas com *notch*; imprime bem em papel/PDF.

---

## Privacidade dos dados

- **Os resultados nunca saem do aparelho por conta do app.** Não há back-end: as
  transcrições, pontuações e o histórico (últimas 30 avaliações) ficam apenas no
  navegador local (`localStorage`) e nos arquivos que você exportar.
- **Atenção ao reconhecimento de voz:** a Web Speech API normalmente **envia o áudio
  captado para um serviço de transcrição do fornecedor do navegador** (por exemplo,
  servidores da Google no Chrome) — por isso ela exige conexão à internet. Ou seja, o
  *áudio* da fala pode ser processado na nuvem, embora o app só armazene o *texto*
  resultante e a pontuação, localmente.
- Para uso clínico, recomenda-se **consentimento informado** e observância das políticas
  institucionais e da LGPD. Onde o processamento em nuvem não for aceitável, utilize o
  **modo digitado**.

---

## Interpretação e pontos de corte

O relatório sinaliza a situação de cada tarefa frente a um **ponto de corte editável**.
Para a categoria **Animais**, o app já sugere cortes ajustados por escolaridade,
baseados no consenso brasileiro (BBRC / Consenso ABN):

| Escolaridade | Ponto de corte (Animais) |
|--------------|:------------------------:|
| Analfabeto | ≤ 8 |
| 1 a 7 anos de estudo | ≤ 11 |
| 8 anos ou mais | ≤ 12 |

Pontuações **iguais ou abaixo** do corte são marcadas como "Abaixo do corte".
Para **Frutas** e para a fluência **fonêmica**, os cortes dependem da idade e da
escolaridade da **norma de referência que você utiliza** — os campos de corte no
relatório são editáveis para que você insira os valores adequados.

> A classificação é um apoio à leitura, **não um diagnóstico**. Sempre correlacione com
> a avaliação clínica e com normas apropriadas à população.

---

## Exportação de resultados

No fim do teste é possível:

- **Imprimir / salvar em PDF** (layout otimizado para impressão);
- **Baixar JSON** — dados estruturados completos (pontuações, listas de itens,
  perseverações, intrusões, transcrições, metadados);
- **Baixar CSV** — planilha para consolidação e análise.

O JSON/CSV inclui versão do instrumento, data, escolaridade, idade e identificação
(quando informados) e a transcrição integral de cada tarefa, permitindo **reconferência
manual** da contagem.

---

## Limitações conhecidas

- Reconhecimento de voz erra com **homófonos**, sotaques, ruído de fundo e fala baixa;
  revise sempre a transcrição.
- O app **não distingue nomes próprios** na fluência fonêmica (a regra pede que sejam
  excluídos) — isso exige conferência do avaliador.
- Os léxicos semânticos são amplos, mas não exaustivos; itens muito regionais ou raros
  podem cair como "intrusão" e precisar de ajuste manual.
- Pontos de corte embutidos referem-se apenas a **Animais**; os demais devem ser
  informados conforme a norma utilizada.

---

## Estrutura do projeto

```
fluencia-verbal/
├── index.html   → aplicação completa (HTML + CSS + JS, sem dependências)
└── README.md    → este documento
```

**Stack:** HTML/CSS/JavaScript puro (*vanilla*), Web Speech API
(`SpeechRecognition` + `SpeechSynthesis`), Web Audio API (bipes), Wake Lock API e
*manifest* de PWA gerado em tempo de execução. Sem frameworks, sem *build*, sem back-end.

Versão do instrumento: **1.1.0**.
