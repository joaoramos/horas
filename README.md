# Horas — Jardim da Mata

Web app para os funcionários registarem as horas de trabalho e manterem o balanço de horas em dia.
Fica em https://horas.jardimdamata.pt/ (requisitos em [brief.md](brief.md)).

## Como funciona

```
Browser ──▶ Cloudflare Worker (horas.jardimdamata.pt) ──▶ Google Apps Script ──▶ Google Sheets
            public/  → páginas                            apps-script/Code.gs
            src/     → API e cálculo do balanço
```

- **`public/`**: a interface (HTML, CSS e JS, sem build). Rotas: `/` (equipa), `/regras` e `/<id>` (ex.: `/mariana`).
- **`src/saldo.js`**: as regras de cálculo (dois blocos por dia, máximo de 7h por dia, ajuste extraordinário, "Tirar o dia", limites mensais, saldo transitado).
- **`src/dados.js`**: lê e grava na folha, através do Apps Script. As leituras ficam 30 segundos em cache.
- **`apps-script/Code.gs`**: script ligado à folha que lê os separadores e grava os registos. Também envia o [resumo semanal por email](#resumo-semanal-por-email) ao executivo.
- **`public/jm/`**: os estilos do site do Jardim da Mata (tokens, `site.css` e `themes.css`), copiados sem alterações.
  A app usa sempre o **Tema 3 — Dinâmico** (`data-theme="tema-3"` no `<html>` de `public/index.html`), sem seletor de temas.
  `public/styles.css` só tem os componentes próprios da app e usa apenas tokens semânticos, para que o tema se aplique.

### Página de cada pessoa

Em "Registar horas", cada semana ocupa a largura toda e mostra os dias numa tabela, com colunas para a entrada e a saída
da manhã, a entrada e a saída da tarde, o ajuste extraordinário, o trabalho do dia, o balanço e a observação.
Ao tocar num dia, abre-se por baixo o formulário para o alterar. As colunas adaptam-se à largura de cada semana
(container queries em `public/styles.css`): num ecrã estreito a observação passa para baixo de cada dia, e no telemóvel
a tabela fica com dia, manhã, tarde e balanço (entrada por cima da saída), com o ajuste e a observação por baixo.

### App no ecrã principal

Cada pessoa abre o seu endereço (ex.: https://horas.jardimdamata.pt/mariana), introduz o PIN e adiciona a página ao ecrã principal:

- **iPhone (Safari):** botão Partilhar › **Adicionar ao ecrã principal**.
- **Android (Chrome):** menu ⋮ › **Adicionar ao ecrã principal** (ou **Instalar app**).

A app chama-se "Horas", tem o ícone das árvores e abre sempre na página onde foi adicionada.
O manifesto é gerado pelo Worker (`/manifest.webmanifest?pagina=/mariana`), e o Worker escreve o link certo no HTML
de cada página. O Safari ignora alterações ao manifesto feitas por JavaScript, por isso os links entre páginas
carregam a página de raiz.

- O PIN fica guardado no telemóvel até a pessoa carregar em **Sair**.
- Ao voltar à app depois de mais de um minuto, os dados são atualizados (exceto se houver um dia aberto para editar, para não perder o que estava a escrever).
- Sem rede, a app abre na mesma e mostra uma mensagem com o botão **Tentar de novo** (`public/sw.js`). Os saldos nunca ficam guardados: vêm sempre da folha.
- Os ícones estão em `public/icones/`, recortados do logótipo em alta resolução do repositório `jardimdamata`.

### Estilos e temas

Os estilos vêm do repositório `jardimdamata`. Depois de os alterar lá, atualize a cópia e faça commit:

```sh
npm run sincronizar-estilos              # assume ../jardimdamata
npm run sincronizar-estilos -- /outro/caminho/jardimdamata
```

A app tem um único tema, o **Tema 3 — Dinâmico**, fixo com `data-theme="tema-3"` no `<html>` de `public/index.html`. Não há seletor de temas:
a sincronização copia só `tokens.css`, os logótipos, `site.css` e `themes.css` (onde está o Tema 3), e não copia `theme-switcher.js`
nem as imagens e o tipo de letra dos outros temas. Se o site mudar o nome do tema ou passar o Tema 3 a ser o tema base,
basta atualizar (ou retirar) o `data-theme` em `public/index.html`.

Os textos tratam as pessoas por tu (ex.: "o teu saldo", "escolhe o teu nome").

Tudo cabe nos planos gratuitos do Cloudflare Workers e do Google Apps Script.

## A folha Google Sheets

| Separador | Colunas | Para quê |
| --- | --- | --- |
| `Funcionarios` | `id`, `nome`, `pin`, `saldo_inicial`, `ativo`, `dias_ferias`, `entrada_manha`, `saida_manha`, `entrada_tarde`, `saida_tarde` | Uma linha por funcionário. O `id` é o endereço (`mariana` → `/mariana`). `saldo_inicial` em horas (ex.: `70`). Escreva `não` em `ativo` para esconder alguém. `dias_ferias` são os dias de férias do ano corrente (ex.: `22`). As quatro colunas de horas são o horário habitual: o bloco da manhã (ex.: `09:30` a `14:00`) e o da tarde (ex.: `15:00` a `18:30`). A pausa é o intervalo entre os dois. |
| `Registos` | `data`, `funcionario`, `horas`, `nota`, `atualizado_em`, `tipo`, `entrada_manha`, `saida_manha`, `entrada_tarde`, `saida_tarde`, `ajuste`, `observacao` | Uma linha por pessoa e por dia útil, com os dois blocos. `ajuste` é o ajuste extraordinário, em horas (ex.: `0,25` ou `-0,75`). `horas` é o desvio face às 8h (ex.: `0,5` ou `-2`), calculado a partir dos blocos e do ajuste. `observacao` é a observação que a pessoa deixou na app (até 300 caracteres); `nota` é para a APJM. `tipo` fica vazio nos dias normais; `férias` marca o dia como férias (só na folha); `folga` ou `greve` marcam um dia tirado na app. A app escreve aqui, e todas as noites acrescenta o horário habitual nos dias que ninguém alterou. Também se pode editar à mão. |
| `Feriados` | `data`, `descricao` | Dias que não contam como dias úteis. Na app aparecem como dias inativos, com a descrição, e não podem ser alterados. |
| `Configuracao` | `chave`, `valor`, `descricao` | Só para o Apps Script (a app não o lê). Na linha `email_resumo`, a coluna `valor` tem quem recebe o resumo semanal (vários endereços separados por vírgulas). |
| `Manual` | — | Texto para o executivo, escrito à mão. Nem a app nem o `Code.gs` o leem. |

### Manutenção da folha

A folha é a fonte de verdade da app: o que lá estiver aparece na app em até 30 segundos.
Estas são as tarefas de quem a mantém (APJM).

#### Todos os meses

- **Depois do fecho de cada mês** (no primeiro dia útil do mês seguinte), abra a página da equipa na app e veja, para cada pessoa, se houve **horas a descontar no salário** (saldo abaixo de −30h) ou **horas perdidas** (acima de +50h). As horas a descontar têm de ser comunicadas ao processamento salarial. A app não o faz.
- **Durante o mês**, veja quem tem a etiqueta "Perto do limite", "Acima de +50h" ou "Abaixo de −30h", e fale com essa pessoa antes do fecho.
- Confirme que o separador `Registos` tem uma linha por pessoa para cada dia útil que passou (o preenchimento é automático, todas as noites). Se faltarem dias seguidos, avise quem mantém a app: o preenchimento só recupera os últimos 31 dias.

#### Todos os anos

- **Antes de 1 de janeiro**, acrescente ao separador `Feriados` os feriados do ano seguinte: os nacionais (incluindo os móveis, como a Sexta-feira Santa e o Corpo de Deus, que mudam de data todos os anos) e o feriado municipal. Uma linha por feriado, com a `data` e a `descricao`.
- Se a APJM decidir que outros dias de encerramento não contam como dia de trabalho (ex.: pontes), acrescente-os também em `Feriados`.
- **No início de janeiro**, atualize `dias_ferias` em `Funcionarios` com os dias de férias de cada pessoa para o novo ano, incluindo os dias do ano anterior que a APJM aceite passar para este. A app conta só as férias do ano corrente.
- Se acrescentar um feriado depois de esse dia já ter passado, apague as linhas desse dia em `Registos` (foram criadas pelo preenchimento noturno).

#### Funcionários (separador `Funcionarios`)

- **Nova pessoa:** acrescente uma linha.
  - O `id` é o endereço da página (ex.: `ana` → https://horas.jardimdamata.pt/ana): só letras minúsculas, números e hífenes.
  - O `pin` é o código de acesso, escrito como texto para não perder zeros à esquerda (ex.: `0427`).
  - Preencha o horário habitual: `entrada_manha` e `saida_manha` (ex.: `09:00` e `13:00`) e `entrada_tarde` e `saida_tarde` (ex.: `14:00` e `18:00`). Os dois blocos devem somar 8 horas.
  - Deixe o `saldo_inicial` a `0`. O saldo inicial fica isento dos limites de +50h e −30h, por isso só serve para saldos anteriores à app.
  - Escreva `sim` em `ativo`.
  - Em `dias_ferias`, indique os dias de férias deste ano (ex.: `22`; se a pessoa entrar a meio do ano, os dias proporcionais). Se ficar vazio, a pessoa vê que os dias ainda não foram indicados.
- **Mudança de horário habitual:** altere as horas dos blocos (`entrada_manha`, `saida_manha`, `entrada_tarde`, `saida_tarde`). Vale para os dias ainda sem registo. Os dias que já estão em `Registos` (passados ou já planeados) mantêm o horário que tinham: corrija-os à mão, se for preciso.
- **Mudança de PIN:** altere o `pin`. Na app, a pessoa terá de introduzir o PIN novo.
- **Saída de uma pessoa:** escreva `não` em `ativo`. Não apague a linha nem os registos dessa pessoa, para manter o histórico.

#### Aprovações e correções (separador `Registos`)

Na app, cada pessoa só pode alterar os dias úteis da semana anterior às duas semanas seguintes, e só até 7 horas a mais ou a menos por dia (ou tirar o dia inteiro, com o link "Tirar o dia"). Tudo o resto faz-se aqui. Registar na folha é a aprovação da APJM, por isso escreva sempre uma `nota` a explicar.

- **Férias:** para cada dia útil de férias, escreva `férias` na coluna `tipo` da linha dessa pessoa nesse dia. Se ainda não houver linha (ex.: férias no futuro), acrescente uma com `data`, `funcionario`, `tipo` = `férias` e, se quiser, uma `nota` (ex.: "Férias de verão"). Uma linha por dia; os fins de semana e feriados não precisam de linha.
  - Um dia de férias não conta para o saldo: os blocos, o `ajuste` e as `horas` dessa linha são ignorados, e também outras linhas desse dia.
  - Na app, o dia aparece como "Férias", inativo, e a pessoa não o pode alterar.
  - O cartão "Saldo de férias", na página de cada pessoa, mostra os dias disponíveis: `dias_ferias` menos os dias úteis marcados como férias nesse ano. Os dias já passados aparecem como usados e os futuros como marcados. Fins de semana e feriados marcados como férias não contam.
  - Para cancelar férias, apague `férias` da coluna `tipo` (ou apague a linha, se for no futuro). O dia volta a ser um dia normal.
  - Não use `-8` para férias: isso desconta 8 horas no saldo.
- **Dia tirado** (exceção para dias de greve e situações pontuais): a pessoa regista-o na app, com o link "Tirar o dia", depois de ter a aprovação prévia do executivo. A app já não pede o motivo: na folha, a linha fica com `tipo` = `folga`, os blocos vazios e `horas` = `-8`. Também se aceita `greve` (dias tirados antes desta mudança, ou registados à mão) e conta da mesma forma. Para o anular na folha, apague o `tipo` e preencha os blocos. Também o pode registar à mão da mesma forma.
  - Um dia tirado conta sempre −8h: os blocos, o `ajuste` e as `horas` dessa linha são ignorados, e também outras linhas desse dia.
- **Ausência de dia completo por outro motivo** (art. 5.º, sempre com aprovação prévia): na linha dessa pessoa nesse dia, apague os blocos e escreva `-8` em `horas`. Se ainda não houver linha, acrescente uma com `data`, `funcionario`, `horas` = `-8` e a `nota`.
- **Ausência de parte do dia com mais de 7 horas:** igual, com as horas em falta (ex.: `-7,5`) e sem blocos.
- **Trabalho ao fim de semana ou num feriado:** acrescente uma linha com as horas trabalhadas em `horas` (ex.: `8`), ou com os blocos (as horas trabalhadas são a soma dos blocos e do `ajuste`). O trabalho ao fim de semana conta para o saldo, mas não aparece no histórico da app; o trabalho num feriado aparece.
- **Gozo de horas positivas que afete os períodos não letivos** (art. 4.º): a autorização é dada fora da app. A pessoa regista as horas na app como habitualmente; se quiser, acrescente uma `nota` nessa linha.
- **Corrigir um dia:** altere os blocos ou o `ajuste` dessa linha. Quando um dia útil tem pelo menos um bloco, o desvio é calculado a partir dos blocos e do ajuste, e a coluna `horas` é ignorada (não precisa de a atualizar). Um bloco só conta com as duas horas preenchidas.
- **Registos antigos** (de antes dos dois blocos) têm a hora de entrada e de saída nas colunas `entrada` e `saida`, e o desvio é calculado com a `pausa` da pessoa em `Funcionarios`. Não apague essas colunas enquanto houver registos antigos: continuam a contar para o saldo. Quando a pessoa altera um desses dias na app, a linha passa a usar os blocos e a `entrada` e a `saida` ficam vazias.
- **Acertar o saldo de alguém:** prefira acrescentar uma linha com as horas e uma `nota`, em vez de mudar o `saldo_inicial`. Assim o acerto fica visível no histórico e conta para os limites.

#### Cuidados

- Não mude os nomes dos separadores (`Funcionarios`, `Registos`, `Feriados`, `Configuracao`) nem os cabeçalhos das colunas, e não apague colunas. Para renomear um separador, é preciso mudar também o nome em `FOLHAS`, no início do `Code.gs`, e publicar uma nova versão do Apps Script. Pode acrescentar colunas novas e ordenar as linhas.
- Não apague linhas de `Registos`, exceto para corrigir um engano. O histórico da app e os fechos de mês dependem delas.
- As datas podem estar em `2026-10-24` ou `24/10/2026`. As horas do dia em `09:30`. As horas em `horas` e em `ajuste` aceitam `1,5`, `-1.25`, `1:30` ou `-2h`.
- A folha tem os PIN de todas as pessoas: partilhe-a só com quem a mantém.
- Os limites (+50h e −30h), a data de início dos limites, o máximo de 7 horas por dia e o máximo de 300 caracteres da observação estão no código da app, não na folha. Para os mudar, fale com quem mantém a app.

## Resumo semanal por email

Todos os sábados, por volta das 18:00 (hora de Lisboa), o Apps Script envia ao executivo da APJM um resumo da semana
(de segunda a domingo), com `MailApp`, a partir da conta Google dona do script:

- **Dias com mais de 2h de desvio**, no topo: cada dia em que alguém ficou mais de 2 horas acima ou abaixo das 8h
  (blocos da manhã e da tarde face ao horário, mais o ajuste extraordinário), os dias tirados (−8h) e o trabalho ao fim
  de semana ou em feriados registado na folha. Exatamente 2h não entra. Mostra a observação da funcionária e a nota da APJM.
- **Por funcionária ativa**, o trabalho e o desvio da semana, e uma tabela com cada dia útil (manhã, tarde, ajuste, trabalho,
  desvio e observação), com os dias em destaque a amarelo. Férias, feriados e dias sem registo aparecem assinalados.
- O saldo total e os limites do mês não vão no email: estão na página da equipa, na app.

As contas seguem as mesmas regras da app (`src/dados.js`), mas são feitas no Apps Script, diretamente a partir da folha.
O limite do destaque (`limiteDestaqueMinutos`), a hora e o endereço da app estão em `RESUMO`, no `Code.gs`.

| Função (Apps Script) | O que faz |
| --- | --- |
| `enviarResumoSemanal` | Envia já o resumo da semana atual. É também a função que o acionador corre aos sábados. |
| `enviarResumoSemanaAnterior` | Envia já o resumo da semana passada (ex.: se o envio de sábado falhou). |
| `criarAcionadorSemanal` | Liga o envio automático (sábados, 18:00, Europe/Lisbon). Pode correr-se outra vez sem duplicar. |
| `removerAcionadorSemanal` | Desliga o envio automático. |
| `verificarResumoSemanal` | Não envia nada: confirma se o acionador existe e quem recebe, e escreve o resultado em `Configuracao`. |

Cada envio, erro e mudança do acionador fica escrito no separador `Configuracao`, nas linhas `acionador`, `ultimo_envio` e
`ultimo_erro` (criadas pelo próprio script). Assim vê-se na folha, sem abrir o Apps Script, se o resumo de sábado saiu.
Os dias úteis antes do início da app (`RESUMO.inicio`, igual a `REGRAS.inicioLimites`) sem registo não aparecem no resumo.

Os destinatários estão no separador `Configuracao`, linha `email_resumo`, coluna `valor` (o email do executivo).
Se estiver vazio, o envio dá erro e o Google avisa por email o dono do script. O Google corre o acionador perto da hora
pedida (até cerca de 15 minutos de diferença).

## Regras de cálculo

As regras seguem o *Regulamento interno de utilização do saldo flexível* da APJM. Estão em [src/saldo.js](src/saldo.js),
e os valores (limites, data de início, máximo diário, passo de 15 minutos, tamanho da observação) em `REGRAS`, no início desse ficheiro.

- Cada dia útil tem dois blocos de trabalho, o da manhã e o da tarde, cada um com hora de entrada e de saída. A pausa é o intervalo entre os dois. O desvio é `bloco da manhã + bloco da tarde + ajuste − 8h` (ex.: 9:30–14:00 e 15:00–19:00 = 8h30, ou seja, +30min). Os dias até ontem estão **confirmados** e contam para o saldo total. Hoje e os dias seguintes estão **planeados**.
- **Horário habitual:** a Vera tem 9:30–14:00 e 15:00–18:30; a Mariana tem 10:00–14:00 e 15:00–19:00 (colunas de `Funcionarios`).
- **Na app**, cada pessoa toca num dia útil e escolhe a hora de entrada e de saída de cada bloco, em intervalos de 15 minutos, e carrega em **Guardar**. Um bloco pode ficar vazio (ex.: só trabalhar de manhã). O desvio tem de ficar entre −7h e +7h (entre 1h e 15h de trabalho). Pode registar a semana anterior e planear as duas seguintes.
- **Ajuste extraordinário:** em cada dia, um ajuste de −7h a +7h, em intervalos de 15 minutos, para trabalho fora dos blocos ou ausências curtas dentro de um bloco. Soma-se aos blocos e conta para o mesmo limite de ±7h por dia.
- **Observação:** em cada dia, um texto até 300 caracteres (coluna `observacao`). Aparece na semana e no histórico.
- **Tirar o dia:** uma exceção, só para dias de greve e situações pontuais, sempre com aprovação prévia do executivo, porque a ausência pode obrigar a contratar alguém para substituir. Usa 8 horas do saldo flexível. Na app é um link discreto ("Tirar o dia") ao lado de **Guardar**. Antes de gravar, a app abre uma janela que explica primeiro esta exceção e depois mostra o dia e o efeito no saldo (−8h, e o saldo antes e depois); só grava depois de a pessoa confirmar que tem a aprovação. Não há escolha de motivo: o dia fica com `tipo` = `folga` na folha. O dia conta −8h (fora do limite de ±7h) e pode ser anulado na app enquanto o dia estiver aberto, voltando ao horário habitual.
- **Todos os dias úteis ficam na folha:** todas as noites (02:00 UTC), um Cron Trigger do Worker acrescenta o horário habitual nos dias úteis já terminados sem registo, desde 1 de dezembro de 2026. Se uma noite falhar, a seguinte recupera os dias em falta (até 31 dias para trás).
- **Na folha**, a APJM regista o que precisa de aprovação e não passa pela app (art. 5.º): outras ausências de dia completo (`horas` = `-8`, sem blocos) e trabalho ao fim de semana ou feriado (`horas` = `8`, ou os blocos). Esse registo é a aprovação. Estes dias aparecem na app como "Registado pela APJM" e não podem ser alterados lá.
- **Limites (art. 2.º):** no fecho de cada mês, o saldo com limites fica entre −30h e +50h. Acima de +50h, as horas a mais perdem-se. Abaixo de −30h, as horas abaixo do limite são descontadas no salário desse mês. O fecho acontece quando termina o último dia do mês. A app guarda o resultado de cada fecho e mostra-o à pessoa e na lista da equipa.
- **Início:** a app e os limites aplicam-se a partir de 1 de dezembro de 2026 (`REGRAS.inicioLimites`). Os registos de teste de outubro e novembro foram apagados da folha a 3 de dezembro de 2026 (há uma cópia no separador `Registos (cópia 2026-12-03)`), e o `saldo_inicial` é o saldo de cada pessoa a 1 de dezembro.
- **Saldo transitado:** o `saldo_inicial` mais o que foi registado antes dessa data. Está isento dos limites e só diminui: as horas de sinal contrário abatem-no primeiro. Por exemplo, a Vera reduz as suas 70h trabalhando menos horas, e só as horas a mais que fizer depois contam para os limites.
- A app avisa quando o saldo com limites passa 80% de um limite (+40h ou −24h) e quando está fora dos limites antes do fecho.

## Instalação

### 1. Google Sheets e Apps Script

1. Crie uma folha Google Sheets.
2. Em **Extensões › Apps Script**, cole o conteúdo de [apps-script/Code.gs](apps-script/Code.gs) e guarde.
3. Escolha a função `configurar` e clique em **Executar**. Autorize o acesso quando for pedido.
   A função cria os separadores (com a Mariana, 70h, e a Vera, 0h) e regista um token no **Registo de execução**. Copie esse token.
4. Na folha, mude os PIN da Mariana e da Vera (vêm como `0000`).
5. Em **Implementar › Nova implementação › Aplicação Web**:
   - Executar como: **Eu**
   - Quem tem acesso: **Qualquer pessoa**

   Copie o URL que termina em `/exec`.

Sempre que alterar o `Code.gs`, faça **Implementar › Gerir implementações › Editar › Nova versão**, para que o URL continue o mesmo.

**Resumo semanal por email.** Depois de colar o `Code.gs` e correr `configurar`:
1. No separador `Configuracao`, escreva o email do executivo na coluna `valor` da linha `email_resumo`.
2. No Apps Script, escolha `enviarResumoSemanal` e clique em **Executar**. Na primeira vez, o Google pede autorização para enviar
   emails e gerir acionadores: aceite. Confirme que o email chegou.
3. Escolha `criarAcionadorSemanal` e clique em **Executar**. O acionador aparece em **Acionadores** (ícone do relógio),
   e a linha `acionador` de `Configuracao` passa a dizer "Ligado".

**Atualizar uma folha antiga.** Sempre que o `Code.gs` traz colunas novas, depois de o colar:
1. Corra outra vez a função `configurar`. Ela acrescenta as colunas que faltam: `dias_ferias`, `entrada_manha`, `saida_manha`, `entrada_tarde` e `saida_tarde` em `Funcionarios`, e `tipo`, `entrada_manha`, `saida_manha`, `entrada_tarde`, `saida_tarde`, `ajuste` e `observacao` em `Registos`. Também preenche o que estiver vazio: o horário habitual da Mariana (10:00–14:00 e 15:00–19:00) e da Vera (09:30–14:00 e 15:00–18:30), e 22 dias de férias para cada pessoa. Não apaga nem altera mais nada: as colunas antigas `entrada`, `saida` e `pausa` ficam, para os registos antigos.
2. Publique a nova versão, como acima.
3. Só depois faça o deploy do Worker (merge para `main`). Um Worker novo com o Apps Script antigo não consegue gravar: as alterações na app e o preenchimento noturno dão erro até o Apps Script ser atualizado.

### 2. Cloudflare (deploy automático a partir do GitHub)

O site é publicado automaticamente sempre que se faz `git push` para o ramo `main` de
[joaoramos/horas](https://github.com/joaoramos/horas), através dos Workers Builds do Cloudflare (gratuitos).
É preciso que o domínio `jardimdamata.pt` esteja na conta Cloudflare.

Configuração (uma única vez):

1. Faça o primeiro `git push` para o GitHub.
2. No painel do Cloudflare, vá a **Workers & Pages › Create › Import a repository**, ligue a conta GitHub e escolha `joaoramos/horas`.
3. Nas definições de build:
   - Project name: **`horas`** (tem de ser igual ao `name` em `wrangler.jsonc`)
   - Build command: **`npm test`** (se os testes falharem, o deploy não avança)
   - Deploy command: **`npx wrangler deploy`**
   - Root directory: deixe vazio
4. Depois do primeiro deploy, em **Settings › Variables and Secrets**, acrescente dois segredos (tipo **Secret**, não Text):
   - `APPS_SCRIPT_URL`: o URL `/exec` do passo 1.5
   - `APPS_SCRIPT_TOKEN`: o token do passo 1.3

   Os segredos mantêm-se entre deploys. As variáveis do tipo Text seriam apagadas no deploy seguinte, porque não estão no `wrangler.jsonc`.
5. Confirme em **Settings › Builds** que o ramo de produção é `main`.

A partir daí, cada `git push` para `main` corre os testes e publica em https://horas.jardimdamata.pt/.
Os pushes para outros ramos geram uma versão de pré-visualização, sem mexer no site.
O progresso e os erros de cada build aparecem no separador **Deployments** do Worker e no próprio commit, no GitHub.

O `wrangler.jsonc` já liga o Worker ao domínio `horas.jardimdamata.pt`. O ficheiro `.node-version` pede Node 22 ao ambiente de build.

### Desenvolvimento local

```sh
cp .dev.vars.example .dev.vars   # DEMO=1: usa dados de exemplo em memória; HOJE=… finge outra data
npm run dev                      # http://localhost:8787 (PIN 1234 e 5678)
npm test
```

É preciso Node 22 ou mais recente. O `package.json` força o `undici` 7.30.1 (em `overrides`), porque o Wrangler 4.152 ainda traz uma versão com vulnerabilidades conhecidas. Pode retirar essa linha quando o Wrangler incluir uma versão corrigida.

## Segurança

- O brief pede uma folha de acesso público. Se a folha for partilhada com "qualquer pessoa com o link", **os PIN ficam visíveis** a quem tiver o link. A app não precisa disso: o Apps Script corre com a sua conta. Recomendo manter a folha privada.
- O URL do Apps Script e o token só existem no Worker. O browser nunca os vê.
- Os PIN curtos protegem pouco contra tentativas repetidas. Para mais proteção, use PIN mais longos ou acrescente um limite de tentativas no Worker.
