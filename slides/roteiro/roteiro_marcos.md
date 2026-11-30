# Roteiro do Marcos — Slides 7, 12 e 13

> **Tempo previsto:** Slide 7 (~1 min 05 s) · Slides 12–13 (~1 min 10 s)  
> **Ritmo:** ~150 palavras por bloco (objetivo e direto ao ponto).

---

## Slide 7 — Consultas: Baseline vs. Otimizado

### Fala (leia ou adapte no seu ritmo)

> "Obrigado, João Marcos. Dividimos os testes em quatro grupos, comparando a **Baseline** — só com chaves primárias — com a **Otimizada**, que ganhou 9 índices.
>
> Primeiro, **busca seletiva** (Q1 a Q4 e Q6): na Baseline, o banco faz **Scan** na tabela inteira. Na Otimizada, vai direto ao dado com **Seek**, usa **cobertura** para não voltar à tabela e, na Q6, faz **leitura reversa**, eliminando o **Sort**.
>
> Segundo, **junção e agregação** (Q5 e Q7): a Q5 troca dois **Hash Match** por **Merge Join** e **Nested Loops**. Já a Q7 muda para **Stream Aggregate**, mas vira uma exceção de desempenho que veremos já nos planos.
>
> Terceiro, **reescrita de SQL** (Q8 a Q10): deixamos os filtros usáveis pelo índice — `LIKE` só com prefixo, `YEAR()` virando intervalo de datas e subconsulta virando `NOT EXISTS`.
>
> Por fim, **escrita** (W1): inserir 10 mil linhas passa de **1 para 4 árvores B+**. Agora o Lizzandro mostra os resultados."

---

### Explicação das afirmações, palavras e conceitos (Slide 7)

#### 1. O que são Baseline e Otimizada
- **Baseline (`Ecommerce_Baseline`):** É o banco "puro", com 6,25 milhões de linhas em 4 tabelas (`Clientes`, `Produtos`, `Pedidos`, `ItensPedido`), tendo **apenas as chaves primárias** (4 índices clusterizados). Serve como referência de comparação.
- **Otimizada (`Ecommerce_Otimizado`):** É um clone idêntico feito via `BACKUP`/`RESTORE` (mesmos dados e mesmas estatísticas iniciais), onde foram criados **9 índices secundários**. Assim, qualquer diferença de tempo ou leitura vem só dos índices (e das reescritas em Q8–Q10).

#### 2. Bloco 1 — Busca seletiva (`Q1–Q4, Q6`)
*Afirmação: "na Baseline faz Scan na tabela inteira; na Otimizada usa Seek, cobertura e leitura reversa sem Sort."*

- **Scan (`Clustered Index Scan`):** O banco lê a tabela inteira, página por página (cada página tem 8 KB). Em `Pedidos` (1,5M de linhas), isso lê **8.090 páginas** mesmo quando a consulta só quer 1 ou 50 linhas.
- **Seek (`Index Seek`):** O banco navega pela árvore B+ do índice (igual ao índice remissivo de um livro) e vai **direto às páginas certas**, lendo de 3 a 34 páginas em vez de 8.090.
- **Cobertura (`Covering Index` / `INCLUDE`):** Normalmente, quando o índice acha uma linha, se faltar alguma coluna do `SELECT`, o banco precisa voltar à tabela principal para buscá-la — esse retorno se chama **Key Lookup**. Um índice de cobertura coloca as colunas extras dentro do próprio índice (`INCLUDE`), eliminando o retorno à tabela (`Q2`, `Q3`, `Q4` e `Q6` fazem isso; na `Q4`, evita 422 *Key Lookups*).
- **Sort e Leitura Reversa (`Q6`):** A `Q6` pede os **50 pedidos mais recentes** (`TOP 50 ORDER BY DataPedido DESC`).
  - Na Baseline, o banco lê todas as 8.090 páginas (**Scan**) e ordena tudo na memória (**Sort**) para pegar os 50 últimos.
  - Na Otimizada, o índice `IX_Pedidos_DataPedido` já guarda as datas em ordem. O banco vai direto ao final da árvore e lê de trás para frente (**leitura reversa / `BACKWARD`**) apenas as **3 primeiras páginas** que encontra — sem precisar de `Sort`.

#### 3. Bloco 2 — Junção e agregação (`Q5, Q7`)
*Afirmação: "Q5 troca dois Hash Match por Merge Join e Nested Loops; Q7 muda para Stream Aggregate e é a exceção."*

- **Hash Match** *(o "hasher")*: É um algoritmo de junção ou agrupamento que monta uma **tabela hash em memória** com os dados de uma tabela para cruzar ou somar com a outra. É a escolha típica quando **não há índice nem ordenação**; consome bastante memória e precisa varrer tabelas inteiras.
  - Na `Q5` (junta `Clientes`, `Pedidos` e `ItensPedido`), a Baseline faz dois `Hash Match` varrendo 28.818 páginas (450 ms).
  - Na `Q7` (`GROUP BY Status`, soma faturamento por status), a Baseline varre `Pedidos` e agrega com `Hash Match [Aggregate]`.
- **Merge Join (`Q5`):** Junta duas tabelas **já ordenadas pela mesma chave** percorrendo as duas listas lado a lado uma única vez. Como `Clientes` e o índice de `Pedidos` estão ordenados por `ClienteID`, a `Q5` usa `Merge Join`.
- **Nested Loops (`Q5`):** É um laço aninhado ("para cada pedido achado, busque os itens dele"). Com índice em `ItensPedido(PedidoID)`, cada volta do laço faz um `Index Seek` rápido em vez de varrer 4,5 milhões de itens. Resultado na `Q5`: cai de 28.818 para 5.295 páginas e de 450 ms para 12 ms (37,5×).
- **Stream Aggregate (`Q7`):** É um operador de agregação (`COUNT`, `SUM`) que lê linhas **já ordenadas** pelo campo do `GROUP BY` (`Status`) e vai acumulando em fluxo contínuo, sem precisar de tabela hash em memória.
- **O que é a exceção da Q7 (que os slides 10–11 explicam depois):**
  - Com o índice `IX_Pedidos_Status_Cov`, as páginas lidas caíram 30% (8.090 → 5.658) e o custo estimado no otimizador caiu de `12,640` para `6,728`.
  - Mesmo assim, o tempo **piorou** de **217 ms para 364 ms** em *Warm Cache* (e 402 → 685 ms em *Cold*).
  - **Por quê?** Na Baseline, o `Hash Match` rodou em **Batch Mode** (processa blocos de centenas de linhas de uma vez, usando muito menos CPU). Na Otimizada, o `Stream Aggregate` rodou em **Row Mode** (processa linha por linha), gastando mais CPU com `MAXDOP 1`. Ou seja: **menos páginas lidas, mas mais lento na prática**.
  - *(Nota sobre nomes no roteiro do grupo: o PDF `roteiro_final.md` cita "Raildom" na fala do slide 7, mas na tabela de divisão os slides 10–11 estão com o "Hermeson". Na fala acima deixamos "veremos já nos planos" para você não chamar o colega errado — confirme com o grupo quem apresenta os slides 10–11.)*

#### 4. Bloco 3 — Reescrita de SQL (`Q8–Q10`)
*Afirmação: "deixamos os filtros usáveis pelo índice: LIKE só com prefixo, YEAR() virando intervalo e subconsulta virando NOT EXISTS."*

- **Por que reescrever?** Um índice em árvore B+ só funciona se o `WHERE` deixar a coluna "limpa" e pesquisável por ordem (**filtro sargável**). Se você aplica função ou busca no meio do texto, o SQL Server ignora o índice e faz **Scan**.
- **`LIKE '%x%'` → `LIKE 'x%'` (`Q8`):**
  - `'%Notebook%'` (curinga no início) pode bater no meio do nome; como a árvore B+ ordena pelo começo do texto, o índice não serve (Scan de 637 páginas, 114 ms).
  - `'Notebook%'` (busca por prefixo) permite navegar pela árvore B+ via `Index Seek` (28 páginas, 1 ms — **114× mais rápido**). Isso funciona porque os nomes no catálogo começam pela categoria.
- **`YEAR(DataPedido) = 2025` → intervalo (`Q9`):**
  - `YEAR(DataPedido)` aplica função na coluna; o banco precisa calcular o ano de 1,5 milhão de linhas uma a uma (8.090 páginas, 226 ms).
  - Trocar por `DataPedido >= '2025-01-01' AND DataPedido < '2026-01-01'` preserva exatamente o mesmo resultado e habilita `Index Seek` (1.565 páginas, 26 ms — **8,69× mais rápido**).
- **Subconsulta → `NOT EXISTS` (`Q10`):**
  - Busca clientes sem pedidos. A versão Baseline usa subconsulta correlacionada com agregação (`WHERE (SELECT MAX(...) ...) IS NULL`), gerando dois `Hash Match` + `Filter` (10.946 páginas, 370,5 ms).
  - Reescrita com `NOT EXISTS`, o otimizador monta um plano mais enxuto (`Merge Join [Left Anti Semi Join]` + `Stream Aggregate`), devolvendo só clientes sem par em `Pedidos` (8.252 páginas, 219,5 ms — **1,69× mais rápido**).

#### 5. Bloco 4 — Escrita (`W1`)
*Afirmação: "inserir 10 mil linhas passa de 1 para 4 árvores B+."*

- **O que a `W1` faz:** Insere 10.000 itens na tabela `ItensPedido` (dentro de uma transação com `ROLLBACK` para não alterar o tamanho da base entre os testes).
- **1 árvore B+ → 4 árvores B+:**
  - Na **Baseline**, `ItensPedido` só tem a chave primária (`PK_ItensPedido`). Cada linha inserida atualiza **1 árvore**.
  - Na **Otimizada**, existem mais 3 índices secundários na tabela (`IX_ItensPedido_PedidoID`, `IX_ItensPedido_ProdutoID` e o índice filtrado `IX_ItensPedido_Desconto_Alto` para `Desconto >= 10.00`). Cada linha inserida dispara o operador `Sequence` e atualiza **até 4 árvores B+** de forma síncrona (*write amplification*).
  - **Consequência:** As leituras lógicas da escrita saltam de 97.154 para 180.057 páginas em *Warm Cache* (**+85,33%**) e de 77.448,5 para 282.476 em *Cold Cache* (**+264,73%**).

---

## Slide 12 e Slide 13 — Conclusão e Referências

### Fala (leia ou adapte no seu ritmo)

#### Slide 12 (Conclusão)
*(Obs.: troque "Hermeson" por "Raildom" caso seja ele no slide 11.)*

> "Obrigado, Hermeson. Para concluir, nossos testes mostram dois lados claros.
>
> Primeiro, na **leitura**: índices e reescrita cortaram até **99,96% de E/S**, eliminaram **Key Lookups** e aceleraram junções e filtros **sargáveis**.
>
> Segundo, **mais índices não significam menor latência**: na escrita, a manutenção de várias árvores encareceu a W1; e na Q7, um plano de menor custo estimado acabou mais lento na execução.
>
> Como **limitações**, executamos sem paralelismo (`MAXDOP 1`), em um único container e dividindo o mesmo SSD do computador. Para **trabalhos futuros**, sugerimos testar paralelismo, **índices colunares** para agregações como a Q7 e cargas concorrentes.
>
> A mensagem final é: índice não é de graça — ele acelera a leitura, encarece a escrita, e o otimizador nem sempre escolhe o melhor plano."

#### Slide 13 (Referências)
> "Estas são as referências do trabalho. Obrigado a todos, estamos à disposição para perguntas."

---

### Explicação das afirmações, palavras e conceitos (Slides 12 e 13)

#### 1. Ganhos de leitura (bullet 1 do slide 12)
- **Até 99,96% menos E/S:** **E/S lógica** é a quantidade de páginas de 8 KB lidas da memória (*buffer pool*). O recorde de `-99,96%` foi na `Q6` (caiu de 8.090 para 3 páginas, mais de 424× mais rápida).
- **Fim dos Key Lookups:** Na `Q4`, incluir as colunas no índice (`INCLUDE`) cortou o plano de 1.296 páginas (com 422 retornos à tabela) para apenas 5 páginas (<1 ms).
- **Junções e predicados sargáveis:** `Q5` acelerou 37,5× com `Merge Join` + `Nested Loops`; `Q8` (`LIKE` por prefixo) acelerou 114×; `Q9` (intervalo de datas) acelerou 8,69×. (**Sargável** = escrito de forma que o índice possa ser usado em `Seek`.)

#### 2. Mais índices ≠ menor latência (bullet 2 do slide 12)
- **Escrita mais cara (`W1`):** Atualizar 4 árvores B+ aumentou o custo de páginas em **+85,33%** em *Warm Cache* e **+264,73%** em *Cold Cache* (tempo subiu de 502 ms para 1.098,5 ms no frio).
- **Plano pior na agregação (`Q7`):** O otimizador escolhe pelo **custo estimado** no papel (`6,728` vs. `12,640`), não pelo tempo real. Ao trocar `Hash Match` (*Batch Mode*) por `Stream Aggregate` (*Row Mode*), reduziu 30% das leituras, mas aumentou o tempo em **67,7%** (217 ms → 364 ms).

#### 3. Limitações (bullet 3 do slide 12)
- **`MAXDOP 1` (*Maximum Degree of Parallelism = 1*):** Travou todas as consultas em **1 único núcleo de CPU**. Fizemos isso de propósito para isolar o efeito dos índices sem interferência de múltiplas threads, mas em produção consultas analíticas costumam rodar em paralelo.
- **Container único no mesmo SSD do host:** O SQL Server 2022 rodou em um Docker (limite de 4 GB de RAM) no mesmo Windows/SSD do notebook. Mesmo limpando o cache do banco nos testes frios (*Cold Cache*), o cache do próprio sistema operacional (Windows) pode suavizar leituras de disco.

#### 4. Trabalhos futuros (bullet 4 do slide 12)
- **Paralelismo:** Repetir os testes com `MAXDOP > 1` para medir como a Q5, Q7 e Q10 se comportam usando vários núcleos.
- **Índices colunares (*Columnstore*):** Índices em árvore B+ guardam dados linha por linha (*Rowstore*). Índices *Columnstore* guardam por **coluna**, são compactados e rodam em *Batch Mode* naturalmente — muito melhores para agregações pesadas como a `Q7`.
- **Cargas concorrentes:** No experimento, cada consulta rodou sozinha. Em um sistema real, dezenas de usuários leem e gravam ao mesmo tempo, disputando memória (*buffer pool*) e travas (*locks*).

#### 5. Slide 13 — Referências
- Não precisa ler nenhum autor; apenas aponte que estão listados e encerre. Caso alguém pergunte o que são, é a base bibliográfica clássica do trabalho: livros padrão de Banco de Dados (Silberschatz, Elmasri/Navathe, Ramakrishnan/Gehrke), o artigo original da árvore B+ (Comer, 1979), artigos clássicos de otimização por custo (Selinger, Graefe, Chaudhuri) e a documentação oficial de processamento de consultas da Microsoft para o SQL Server 2022.

---

## Cola rápida para possíveis perguntas na sua parte

- **"Por que não criar índice em tudo?"** → Porque cada índice consome espaço e obriga atualização síncrona nas escritas (`W1` subiu +85,33% em páginas lidas no quente e +264,73% no frio), além de poder induzir planos piores em agregações (`Q7`).
- **"O que é um predicado sargável?"** → É um filtro escrito para o índice conseguir fazer *Seek*, sem funções na coluna (`YEAR(col)`) e sem curinga no começo (`'%texto%'`).
- **"Por que travar em MAXDOP 1?"** → Para isolar o efeito puro dos índices sem ruído de paralelismo dentro do container de 4 GB.
