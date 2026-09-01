# Briefing — Simulador de chaveamento Duel King

## 1. Contexto

O Duel King é uma competição de velocross disputada no formato de arrancada: duas motos largam lado a lado em uma reta, quem cruza primeiro avança, quem perde é eliminado. O mata-mata exige que a chave principal tenha um número de pilotos que seja potência de 2 (32, 16, 8, 4, 2), mas o número de inscritos que aparece no dia nunca é redondo.

A mecânica adotada resolve isso com uma **rodada de entrada**: os pilotos mais rápidos do prólogo cronometrado entram direto na chave de 32, e os demais disputam entre si as vagas restantes. Assim qualquer número de inscritos entre 33 e 64 fecha em 32 exatos, sem W.O. e sem perder inscrição.

Este documento é o briefing para construir a ferramenta que demonstra essa mecânica.

## 2. Objetivo do entregável

Um arquivo HTML único onde o usuário informa o número de inscritos e recebe a simulação completa do evento, fase por fase, até a final.

**Público-alvo:** a organização do evento (diretor de prova, comissário e patrocinadores). São pessoas que entendem de competição mas não de matemática de chaveamento. A ferramenta precisa convencê-los de que a mecânica é justa e operacionalmente viável.

**Trabalho principal da página:** provar que a conta fecha para qualquer número de inscritos, e mostrar quanto tempo de pista o evento vai consumir.

## 3. Entrada

Um campo numérico único: **número de inscritos que completaram passagem válida no prólogo**.

- Faixa aceita: 33 a 64
- Valor padrão ao carregar a página: 48
- O campo deve aceitar digitação direta e ter botões de −1 / +1
- A simulação recalcula ao vivo, sem botão de confirmar

**Validação:**

| Situação | Comportamento |
|---|---|
| Valor abaixo de 33 | Mensagem inline: "Com 32 inscritos ou menos a chave já fecha sozinha — a rodada de entrada não é necessária." Não renderiza a simulação. |
| Valor acima de 64 | Mensagem inline: "Acima de 64 inscritos o evento precisa de uma chave de 64. Ajuste o campo ou fale com a direção de prova." Não renderiza a simulação. |
| Campo vazio ou não numérico | Mensagem inline: "Informe o número de inscritos." |

A mensagem de erro aparece ao lado do campo, em texto normal. Nada de alerta modal.

**Controles secundários** (podem ficar em uma linha discreta abaixo do campo principal, com valores padrão preenchidos):

- Minutos por duelo — padrão 3
- Intervalo entre largadas do prólogo, em segundos — padrão 90

Ambos alimentam apenas a estimativa de duração.

## 4. Regras de cálculo

Toda a matemática da ferramenta sai destas identidades. `N` é o número de inscritos, `P` é o tamanho da chave principal (fixo em 32 nesta versão).

```js
const P = 32;

const diretos       = 2 * P - N;        // entram direto na chave
const naEntrada     = 2 * (N - P);      // disputam a rodada de entrada
const duelosEntrada = N - P;            // duelos da rodada de entrada
const vagasEntrada  = N - P;            // vencedores que completam a chave
const totalDuelos   = N - 1;            // duelos do evento inteiro
const largadasPrologo = Math.ceil(N / 2);
```

**Invariantes que devem ser verdadeiros para todo N na faixa.** Implemente como assertivas em tempo de execução — se qualquer uma falhar, a página deve exibir um aviso de erro em vez da simulação:

1. `diretos + naEntrada === N`
2. `diretos + vagasEntrada === P`
3. `naEntrada` é sempre par
4. `diretos >= 0` e `naEntrada >= 2`

### Composição dos grupos

Os pilotos são identificados pela colocação no prólogo: 1º é o mais rápido, Nº é o mais lento.

- **Classificados diretos:** do 1º ao `diretos`-ésimo
- **Rodada de entrada:** do `(diretos + 1)`-ésimo ao Nº

### Pareamento da rodada de entrada

Cruzado: o melhor colocado do grupo enfrenta o pior, o segundo melhor enfrenta o penúltimo, e assim por diante.

```js
const pares = [];
for (let i = 0; i < duelosEntrada; i++) {
  pares.push({
    duelo: i + 1,
    ladoA: diretos + 1 + i,   // colocação no prólogo
    ladoB: N - i
  });
}
```

### Rodadas da chave principal

A partir de 32 pilotos, cada rodada tem metade dos duelos da anterior. Nomeie assim, pelo número de pilotos que entram na rodada:

| Pilotos na rodada | Nome | Duelos |
|---|---|---|
| 32 | Rodada dos 32 | 16 |
| 16 | Oitavas de final | 8 |
| 8 | Quartas de final | 4 |
| 4 | Semifinal | 2 |
| 2 | Final | 1 |

### Estimativa de duração

```js
const minutosPrologo = (largadasPrologo * intervaloPrologoSeg) / 60;
const minutosDuelos  = totalDuelos * minutosPorDuelo;
```

Exiba as duas parcelas separadas e o total, formatados como `2h35`. Deixe explícito na interface que a estimativa não inclui intervalos, cerimônia de largada, premiação ou paradas para manutenção da pista.

## 5. Saída

A página renderiza cinco blocos, nesta ordem.

### 5.1 Resumo

O número que importa em destaque: **quantos duelos o evento inteiro tem** (`N − 1`), com a duração estimada logo abaixo. Ao lado, os três números que descrevem o corte:

- Classificados diretos
- Pilotos na rodada de entrada
- Vagas em disputa na rodada de entrada

### 5.2 Como a conta fecha

Uma linha de verificação legível, montada com os valores reais. Exemplo para N = 48:

> 16 classificados diretos + 16 vencedores da rodada de entrada = 32 pilotos na chave principal

Abaixo dela, em uma linha menor, a fórmula genérica com os números substituídos:

> Diretos = 64 − 48 = 16 · Rodada de entrada = 2 × (48 − 32) = 32 pilotos

Este bloco é o que convence a organização. Ele precisa ser lido em cinco segundos.

### 5.3 Funil de fases

Uma tabela com uma linha por fase do evento, da primeira à final:

| Coluna | Conteúdo |
|---|---|
| Fase | Nome da fase |
| Entram | Quantos pilotos disputam |
| Duelos | Quantas corridas |
| Passam | Quantos avançam |
| Como se classificam | Critério, em uma frase |

A coluna "Como se classificam" traz o texto correspondente:

- **Prólogo:** "Passagem cronometrada individual. Ninguém é eliminado — define o ranking de 1º a Nº."
- **Rodada de entrada:** "Duelo direto, pareamento cruzado. Vence quem cruzar a reta primeiro."
- **Rodada dos 32 em diante:** "Duelo direto. Vence quem cruzar a reta primeiro."

Se `diretos > 0`, insira uma linha visualmente distinta entre o prólogo e a rodada de entrada, marcando que os N primeiros colocados pulam a rodada de entrada e entram direto na chave. Se `diretos === 0` (caso N = 64), essa linha não aparece.

### 5.4 Grade da rodada de entrada

A lista completa dos duelos, com as colocações reais. Formato de cada linha:

> Duelo 1 — 17º × 48º

Com 33 inscritos isso é um duelo só; com 64 são 32. Organize em colunas para caber na tela sem rolagem excessiva, e garanta que imprima bem.

### 5.5 Grade da chave principal

Os 16 duelos da Rodada dos 32, com pareamento cruzado entre as 32 vagas. As vagas ocupadas por classificados diretos mostram a colocação do prólogo; as vagas ocupadas por vencedores da rodada de entrada mostram a origem.

> Duelo 1 — 1º × Vencedor do duelo 16 da entrada

Regra de preenchimento: os classificados diretos ocupam as cabeças de chave 1 a `diretos`; os vencedores da rodada de entrada ocupam as cabeças `diretos + 1` a 32, na ordem dos duelos de entrada. O pareamento da Rodada dos 32 é cruzado: cabeça 1 × cabeça 32, cabeça 2 × cabeça 31, e assim por diante.

Das oitavas em diante não há grade — apenas o funil da seção 5.3, já que os confrontos dependem dos resultados.

## 6. Regras de prova a exibir na página

Um bloco de texto fixo ao final, porque a organização vai perguntar. Não precisa ser configurável.

- **Definição de N.** Considera-se inscrito, para efeito de chaveamento, o piloto que completar passagem válida no prólogo. Quem não largar ou não completar não entra na conta.
- **Escolha de raia.** Em todos os duelos, o piloto de melhor colocação no prólogo escolhe a raia.
- **Cronometragem.** Todos os duelos são cronometrados. O tempo serve de desempate, alimenta o ranking da temporada e é o registro oficial de recordes da pista.
- **Queima de largada.** Largada antecipada elimina o piloto do duelo, independentemente da ordem de chegada.
- **Publicação.** O chaveamento é publicado após o encerramento do prólogo e não é alterado depois disso.

## 7. Requisitos técnicos

- **Arquivo único.** Um `.html` com CSS e JS embutidos. Sem build, sem dependências externas, sem CDN. Precisa abrir com duplo clique e funcionar offline — vai circular por WhatsApp e e-mail.
- **Responsivo.** Precisa ser legível no celular, porque metade da organização vai abrir pelo telefone.
- **Imprimível.** Uma folha de estilo `@media print` que esconda os controles e renderize a simulação em preto sobre branco, cabendo em uma ou duas páginas A4. A organização vai querer levar impresso para a reunião.
- **Botão de imprimir** visível, chamando `window.print()`. Rótulo: "Imprimir simulação".
- **Sem estado persistido.** Nada de localStorage.
- **Acessibilidade:** foco de teclado visível, contraste adequado, o campo numérico com `<label>` associado.

## 8. Direção visual

O assunto é moto de trilha, arrancada, poeira e cronômetro. A página não deve parecer um dashboard de SaaS nem uma calculadora financeira.

- **Densidade sobre decoração.** Isto é um documento técnico que precisa ser aprovado, não uma landing page. Números grandes onde a decisão acontece, o resto compacto e legível.
- **Uma cor de destaque só**, usada para marcar o caminho do piloto pelo funil. Todo o resto em neutros. Evite o par cream de fundo com acento terracota, que é o padrão automático.
- **Tipografia:** no máximo duas famílias, com contraste claro entre elas. Números de colocação e tempos pedem uma face com algarismos tabulares para as colunas alinharem.
- **A tabela do funil é o elemento principal da página.** É onde a organização vai passar o dedo lendo. Dê a ela o melhor espaço vertical e a maior atenção de acabamento.
- **Sem animação de entrada** em seções. A única transição aceitável é o recálculo dos números quando o usuário muda o campo — e mesmo essa deve ser instantânea ou quase.
- Sem rótulos em caixa alta espaçada, sem numeração decorativa 01/02/03, sem cartões arredondados idênticos empilhados.

Cabeçalho: nome do evento, uma linha explicando o que a página faz. Sem hero, sem imagem.

## 9. Casos de teste

A implementação precisa reproduzir exatamente estes valores.

| N | Diretos | Na entrada | Duelos entrada | Chave | Total de duelos |
|---|---|---|---|---|---|
| 33 | 31 | 2 | 1 | 32 | 32 |
| 36 | 28 | 8 | 4 | 32 | 35 |
| 40 | 24 | 16 | 8 | 32 | 39 |
| 45 | 19 | 26 | 13 | 32 | 44 |
| 48 | 16 | 32 | 16 | 32 | 47 |
| 52 | 12 | 40 | 20 | 32 | 51 |
| 57 | 7 | 50 | 25 | 32 | 56 |
| 64 | 0 | 64 | 32 | 32 | 63 |

Pareamento esperado da rodada de entrada com N = 48 (16 duelos): 17º×48º, 18º×47º, 19º×46º, 20º×45º, 21º×44º, 22º×43º, 23º×42º, 24º×41º, 25º×40º, 26º×39º, 27º×38º, 28º×37º, 29º×36º, 30º×35º, 31º×34º, 32º×33º.

Casos de borda a conferir manualmente:

- **N = 33** — 31 diretos e um único duelo de entrada. A grade da rodada de entrada tem uma linha só e não pode quebrar o layout.
- **N = 64** — zero classificados diretos. A linha de classificados diretos do funil precisa sumir, e a frase de fechamento vira "0 classificados diretos + 32 vencedores da rodada de entrada = 32".

## 10. Fora de escopo

Não implemente nada disso nesta versão:

- Simulação de resultados dos duelos ou sorteio de vencedores
- Mecânica alternativa de lucky losers
- Chave de 64 para eventos acima de 64 inscritos
- Cadastro de nomes de pilotos
- Exportação para PDF ou planilha além do `window.print()`
- Duplo eliminatório na fase final

Se sobrar tempo, o item mais provável de virar a próxima versão é a chave de 64. Deixe a constante `P = 32` isolada no topo do script, com comentário, para facilitar.

## 11. Critérios de aceite

1. Digitar qualquer valor de 33 a 64 produz uma simulação completa, sem erro de console.
2. Todos os oito casos de teste da seção 9 batem exatamente.
3. As quatro invariantes da seção 4 são verificadas em tempo de execução.
4. Valores fora da faixa mostram a mensagem correspondente e não renderizam simulação parcial ou quebrada.
5. A soma da coluna "Duelos" do funil, incluindo a rodada de entrada, é igual a `N − 1`.
6. A página abre offline com duplo clique, sem servidor.
7. A versão impressa cabe em no máximo duas folhas A4 e não corta nenhuma tabela no meio de uma linha.
8. Legível e utilizável em tela de 375px de largura.
