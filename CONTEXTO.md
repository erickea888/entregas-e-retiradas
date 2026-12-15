# CONTEXTO: Entregas e Retiradas

Leia este arquivo primeiro. Ele resume o estado do módulo e as decisões já tomadas, para continuar o trabalho sem recomeçar.

Autor: Erick Rodrigues (github.com/erickea888). Idioma do produto e da conversa: português do Brasil.

## O que é

Módulo de logística de um sistema de suprimentos: quem precisa de uma entrega ou retirada de material (obras, manutenção, administrativo) cadastra uma **viagem**, e o motorista executa. O motorista usa o **celular**, então o módulo deve ser pensado primeiro para tela pequena.

Este repositório é um protótipo para portfólio e para mostrar a um engenheiro de software. Ele é **autônomo**: um único `index.html` (HTML, CSS e JavaScript puros, sem build), com dados fictícios. Na implantação real vai ganhar login e banco de dados (Firebase foi a sugestão).

> **Repositório privado por enquanto.** A marca da empresa já foi removida, mas os dados de exemplo ainda precisam de revisão (veja "Pendências"). Só deixe público depois disso e da revisão de segurança.

## Estado atual (`index.html`, cerca de 1.550 linhas)

- **Nova viagem em uma tela só** (antes era um assistente em etapas): dados da viagem + cartão "Endereço de origem (retirada)" + "Endereço de entrega (destino)", com "Adicionar parada no caminho" entre os dois. O solicitante escreve os endereços; o CEP é **opcional** e só ajuda a preencher (ViaCEP, coordenadas pela AwesomeAPI). Obrigatórios: endereço, número, bairro, cidade e UF de cada parada; os que faltam ficam em vermelho ao clicar em "Criar viagem". Cada bloco (Dados, origem, paradas, entrega) recolhe pela seta ao lado do título e mostra um resumo de uma linha; um bloco recolhido com campo faltando abre sozinho ao criar (`definirRecolhidaNv`, estado em `wiz.recolhidas` e `wiz.dadosRecolhido`). A rolagem da página de trás fica travada com o formulário aberto. Estado: `wiz = {dados, paradas}`; funções `renderParadasForm`, `htmlParadaForm`, `buscarCepParada`, `validarFormularioEr`, `travarRolagemFundoEr`.
- **Painel de quem pede** (lista "Viagens"; ao lado, o botão "Roteiro do Dia ↗" que abre o Google Maps): quadros de resumo clicáveis, status único `etapaSolicitante` (aguardando → aceita → em_rota → concluida) com barra de progresso, coluna Motorista, rota curta (bairros ou cidades), grupos por data (concluídas antigas recolhidas), botão "Minhas viagens" (compara com o nome em "Definir meu usuário") e alerta de responsável não cadastrado. No celular a lista vira cartões e o formulário ocupa a tela inteira.
- **Paradas:** a primeira é a retirada; a última endereço informado é o **destino final**; as do meio são **intermediárias** (o motorista passa por vários locais até chegar ao destino).
- **Roteiro do Dia:** abre no Google Maps (ver "Decisões já tomadas"). Não há mais mapa dentro do app.
- **Minhas corridas (visão do motorista, celular primeiro):** "Entrar como" com os motoristas cadastrados (`MOTORISTAS_SEED`, login simulado). Depois de entrar, no celular some o topo do sistema e fica só uma barra (nome, Trocar, tema, Painel). No topo vem a **corrida atual** (em rota primeiro; `corridasSeparadasMc`) com bolinhas de progresso, endereço grande (`htmlEnderecoGrande`) e um botão **Navegar** que lembra o app escolhido (Google Maps ou Waze, `MAPA_APP_KEY`). Embaixo: Novas para aceitar, Próximas aceitas e Concluídas hoje. **Ordem das corridas = ordem do Roteiro do Dia** (dias mais antigos primeiro; no mesmo dia, a posição da corrida na rota de "vizinho mais próximo"), com o selo "Nª no roteiro"; a corrida em rota continua sendo a atual até terminar. Lógica compartilhada com o mapa: `viagensDoRoteiro`, `ordenarEtapasRoteiro`, `posicoesNoRoteiro`. A **ação principal fica fixa no rodapé** (`renderAcaoFixaMc`): Aceitar → Iniciar rota → Cheguei na retirada/parada/entrega → Concluir. "Cheguei" abre uma janela (`abrirConfirmacaoChegadaMc`) para confirmar **Material coletado / Parada feita / Entregue**; na entrega o **nome de quem recebeu** é obrigatório, com foto (reduzida para 1280 px) e observação opcionais. Isso fica em `parada.comprovante` e aparece no detalhe da viagem e no histórico. O aceite é um marcador (`v.aceitaEm`), não um status novo.
- Solicitante é texto livre obrigatório (sem lista de sugestões). O mapa do Roteiro fica numa camada isolada para não passar por cima das janelas.
- Tema claro/escuro, perfil do usuário (nome) em localStorage, dados de exemplo fixos (sem sorteio), com viagens de exemplo, inclusive uma com parada intermediária.
- Visual igual ao da Requisição de Compras (mesmas cores, cartões, gaveta de detalhe).

Funções e estados importantes: `LOCAIS_SEED`, `SETORES_ER`, `TIPO_PARADA_LABEL`, `ETAPA_UI`, `esc`, `tipoParada`, `rotuloParada`, `enderecoCompleto`, `paradasDaViagem`, `nIntermed`, `renderPercursoDrawer`, `geocodificarParada`; estado do wizard `wiz = {passo, dados, paradas}`; ids `wizVoltar`, `wizContinuar`, `wizAdicionar`, `wizConcluir`, `wizRemover`, `pCep`, `pNumero`, `pEndereco`, `pBairro`, `pCidade`, `pEstado`, `pInstrucoes`, `pAnexoInput`, `pAnexoLista`.

## Decisões já tomadas

- **Sem vínculo com requisição de compras.** Foi removido de propósito; a viagem não referencia uma requisição.
- **Regras da tela do motorista (confirmadas pelo autor em 26/10/2026):** nome em Responsável que bate com o cadastro é gravado como no cadastro; nome não cadastrado é aceito, mas não aparece para nenhum motorista. Trocar o Responsável ao editar apaga o aceite. Chegadas marcadas em ordem e só depois de Iniciar rota, com Desfazer na última. Concluir só depois de todas as paradas. Recusar corrida, botão Ligar e foto/assinatura ficaram para depois.
- **Permissões de status (definidas pelo autor em 26/10/2026):** pelo painel, só o **gestor geral da conta** muda o status, inclusive arrastando no Kanban (para os outros os cards não arrastam e aparece um aviso). Depois de **Em rota**, entende-se que o motorista está executando: só o **motorista da viagem** ou o gestor pode dar como **Concluída**. O gestor é marcado em "Definir meu usuário" (caixa "Sou gestor geral", chave `suprimentos-demo-entregas-usuario-gestor`); regras em `podeMudarStatusEr` e `motivoSemPermissaoEr`. **Editar:** quem pediu, enquanto pendente; o gestor sempre (`podeEditarEr`). **Cancelar:** quem pediu ou o gestor, enquanto pendente, com **motivo obrigatório**: status `cancelada`, dados em `v.cancelamento`, entra no histórico e o motorista vê o aviso em Minhas corridas (`podeCancelarEr`). **Excluir:** só o gestor (`podeExcluirEr`); quem pede usa Cancelar, que mantém o histórico. Os botões sem permissão nem aparecem.
- **Várias pessoas pedindo para o mesmo motorista (definido em 26/10/2026):** quem decide se leva junto é o **motorista** (carro cheio, peso, precisa de ajuda). (A) A Nova Viagem mostra a **agenda do motorista no dia** (corridas, paradas, km, término previsto, alerta se passar das 18:00; `estimarAgendaEr`). (B) Se ele já vai ao **mesmo endereço no mesmo dia**, o cartão do endereço avisa e diz que ele decide (`chaveEnderecoEr`). Campo opcional **Tamanho da carga** (`v.carga`). Na tela do motorista: selos de carga e "mesmo local"; três respostas para corrida nova: **Aceitar**, **Aceitar com ajudante** (`v.precisaAjudante`) e **Não consigo** com motivo pronto (`v.recusa`, histórico em `v.recusas`). A recusa não apaga nada: a viagem fica "Aguardando motorista" em vermelho no painel e no alerta "precisam de atenção"; qualquer edição (trocar motorista, data ou carga) devolve ao motorista. Recusadas saem do roteiro. (C) Corrida nova que chega com a tela aberta mostra aviso 🔔 no topo, sem trocar a corrida atual.
- Anexos funcionam como na Requisição de Compras (múltiplos, com limite de tamanho por arquivo).
- O motorista é o usuário final no celular: toque grande (44 px), campos de 16 px (evita zoom no iPhone), layout em cartões.
- Os sistemas de mapa e CEP são gratuitos e públicos, só para demonstração. Em produção, trocar por serviço contratado (rota e mapa com chave de API e contrato).

- **Relatório da viagem concluída (PDF, 25/11/2026):** botão "Baixar relatório (PDF)" no detalhe da viagem e no menu "⋮" (só quando Concluída); na tela do motorista, link discreto "Relatório (PDF)" no cartão concluído, que abre o Compartilhar do celular quando possível. O PDF traz resumo (solicitante, motorista, datas, tempo total, distância pelas ruas para controle de custo), percurso com o que foi feito em cada parada, **fotos da retirada e da entrega** e o histórico. Gerado no navegador com jsPDF (cdnjs, carregado só ao clicar): `gerarRelatorioPdf`, `baixarRelatorioEr`.

- **Roteiro do Dia no Google Maps (aprovado pelo autor e levado ao `main` em 15/12/2026).** Na visão de quem solicita, o botão "Roteiro do Dia ↗" não abre mais um mapa dentro do app: abre o **Google Maps** em outra aba, saindo da base (Osasco) e passando pelas paradas na ordem do roteiro. Se só um motorista tem viagens hoje, abre direto; se há mais de um, uma janelinha mostra data e um botão por motorista. Até 10 paradas por link (mais que isso vira "Paradas 1 a 10", "11 a 15"). Saíram o mapa interno (Leaflet), a linha do tempo de horários e o "Mover p/ amanhã" (decisão do autor). Ao salvar uma viagem sem coordenadas, o endereço é geocodificado em segundo plano para a ordem ficar certa. Funções: `paradasDoRoteiro`, `linksGoogleMapsRoteiro`, `roteirosDoDia`.

- **Abre vazio por padrão (decisão do autor, 15/12/2026):** o site abre sem viagens, para testar do zero; com `?exemplos=1` no endereço carrega as viagens de exemplo (demonstração). Link no rodapé do menu lateral para alternar. Os dados continuam só na memória da página: recarregar apaga o que foi criado.

- **Regras do dia do motorista (autor, 15/12/2026):** sai da base às **08:00**; **almoço de 1 hora** (das 12:00 às 13:00, ou pelo menos 1h): entra na estimativa quando o dia passa do meio-dia; **rodízio de SP às quartas-feiras**: paradas no centro expandido só entre **10:00 e 17:00** (o roteiro começa pelas paradas de fora e, se precisar, espera dar 10:00; alerta se alguma ficar no rodízio depois das 17:00). Expediente até 18:00. A zona é um contorno aproximado do minianel viário (`RODIZIO_ZONA`); endereço em São Paulo sem posição exata conta como dentro, por segurança. O relógio fica em `ordenarEtapasRoteiro` (usada pela agenda da Nova Viagem, pela ordem do motorista e pelo link do Google Maps). Na versão real: dia do rodízio por veículo (final da placa) e mapa oficial da CET.

## Melhorias a implementar (lista do autor, juntar e fazer de uma vez quando ele avisar)

> **Status (15/12/2026):** as melhorias 1 a 7 foram implementadas na branch **`rascunho-melhorias`** para o autor testar (a 8 foi adiada). Decisões tomadas por Claude nos pontos ainda sem resposta (confirmar com o autor): nome "Normal" no nível do meio; horário = "chegar na retirada até"; peso e m³ opcionais, por viagem, com a opção "precisa de 2 pessoas" separada; cancelamento dos dois lados vale para aceita **e** em rota, com motivo obrigatório; telefone fictício dos motoristas e campo "Telefone para contato" na Nova Viagem; sugestão de trajeto com **OSRM** (ruas reais, sem trânsito ao vivo), corridas em rota travadas no começo e urgentes logo depois; média de tempo por endereço guardada no navegador (localStorage) até existir banco de dados.

1. **Data da viagem visível no card**, tanto na Lista quanto no Kanban (hoje o Kanban não mostra data). Confirmado: é a **data da viagem** (dia em que o motorista vai retirar).
2. **Botão "Sugestão de trajeto do dia"** (só no **modo gestor**), ao lado do "Roteiro do Dia". Respostas do autor (15/12/2026): é **por motorista** (escolhe o motorista, como no Roteiro do Dia); abre uma **prévia** da ordem sugerida para **otimizar o tempo do dia**, indicando qual endereço/card fazer primeiro; se o gestor gostar, **aplica** e a ordem das corridas muda (inclusive no celular do motorista); **só o gestor vê o botão e aprova** — o motorista **não tem** o botão de sugestão, só **recebe a informação** de que a ordem foi alterada pelo gestor; **corrida em andamento (em rota) não pode ser alterada**; mostrar o **ganho de tempo e de km** em relação à ordem atual; os números têm que vir de uma **consulta de rota real no momento** (Google Maps ou Waze), não de linha reta. *Dúvida técnica a decidir no final:* o link do Google Maps não devolve tempo nem km, e o Waze não tem consulta pública. Opções: (i) protótipo com **OSRM** (ruas reais, grátis, sem trânsito ao vivo), já usado no relatório; (ii) **Google Routes API** (trânsito real, mas paga, com chave e precisando de um servidor para não expor a chave), que seria o caminho na versão real.
3. **Tempo parado em cada endereço (aprender com o histórico).** Hoje o "Cheguei" registra a chegada e a confirmação no mesmo instante. Ideia do autor (15/12/2026): separar em **dois momentos** — (1) **Cheguei** (marca a chegada) e (2) **Finalizar retirada/entrega**, que exige a **foto**; o tempo entre os dois é o **tempo parado no local**. Esse tempo fica guardado **por endereço** (CEP + número) e, com várias corridas ao longo dos dias, o sistema calcula a **média** daquele endereço. Essa média passa a ser usada na **estimativa da Nova Viagem** (no lugar dos 20 min fixos por parada). Precisa de **banco de dados** para guardar o histórico entre os dias (no protótipo, simular). Respostas do autor (15/12/2026):
   - **Foto obrigatória** para finalizar **toda** parada (retirada, parada no caminho e entrega).
   - A média vale **a partir da primeira visita**.
   - Tempos de **3 horas ou mais são ignorados** no cálculo da média.
   - **Lembretes ao motorista dentro da plataforma** enquanto ele está parado sem finalizar: aos **30 min** ("ainda está aguardando?"), depois **50 min, 1h20, 1h40 e 2h**; passou de **2h**, aviso claro de que **precisa finalizar**.
   - Na Nova Viagem **não mostrar texto de média**: só usar os tempos na soma da estimativa e deixar claro que é **estimativa, podendo ser menor ou maior**.
4. **Trocar "Tamanho da carga" por PESO (kg) e VOLUME (m³)**, que é o padrão usado pelas transportadoras (ideia do autor, 15/12/2026). *Dúvidas a confirmar no final:* (a) os dois campos são **obrigatórios** ou opcionais? (b) informados **por viagem** (total) ou **por parada** (o que retira em cada local)? (c) manter também a opção **"precisa de 2 pessoas"** (ou ajudante) separada do peso? (d) ter uma ajuda para calcular o m³ a partir das **medidas** (comprimento × largura × altura)? (e) cadastrar a **capacidade do veículo** (kg e m³) para o sistema avisar quando o dia passar do que cabe no carro?
5. **Horário de chegada (opcional)** junto da data da viagem, para atividades que dependem de horário. Quando a pessoa informa o horário, essa viagem passa a ter **prioridade sobre as sem horário** no roteiro (ideia do autor, 15/12/2026). *Dúvidas a confirmar no final:* (a) o horário vale para a **viagem toda** ou **por parada** (ex.: "retirar até 10h", "entregar às 14h")? (b) é **"chegar até"** (prazo), **"a partir de"** ou uma **janela** (das 9h às 11h)? (c) se a estimativa mostrar que **não dá para cumprir** o horário, avisar quem está pedindo?
6. **Prioridade da viagem** com 4 níveis e um **ícone ⓘ pequeno** ao lado do campo que explica cada um. O autor sugeriu Urgência / Alta / Média / Baixa e pediu sugestão de nomes. *Sugestão de Claude (confirmar no final):* **🔴 Urgente** (precisa ser feito o quanto antes, passa na frente de tudo), **🟠 Alta** (importante, fazer logo no dia), **🔵 Normal** (padrão, segue a ordem do roteiro), **⚪ Baixa** (pode esperar, encaixar quando houver tempo). Respostas do autor (15/12/2026): **o próprio solicitante** marca a prioridade, inclusive Urgente; a prioridade **influencia a ordem** do roteiro e da sugestão de trajeto (Urgente > com horário > Alta > Normal > Baixa); **selo colorido** no card da Lista, do Kanban e do motorista, com **destaque especial para Urgente**. *Ainda a confirmar:* nomes sugeridos (Urgente / Alta / Normal / Baixa) ou "Média" no lugar de "Normal".
7. **Cancelamento depois do aceite (autor, 15/12/2026).** Antes do aceite, o solicitante cancela a própria corrida direto. **Depois do aceite, o cancelamento precisa dos dois lados:**
   - **Solicitante pede:** clica em **Cancelar** → vira um **pedido de cancelamento**; a tela mostra o **telefone do motorista** para ligar; o motorista **aceita o cancelamento** na tela dele e só então a corrida é cancelada.
   - **Motorista pede (inverso):** a tela do motorista ganha o botão **Cancelar corrida** → vira um **pedido de cancelamento**; aparece para ele o **telefone do solicitante** para ligar; o **solicitante aceita** e só então cancela.
   - **Se o outro lado não aceitar, a corrida continua normalmente.**
   - **Gestor não muda:** tem poder total e cancela direto em qualquer caso.
   - Os telefones viriam do cadastro de usuários (melhoria 8), que foi **adiado**. *Enquanto isso, a confirmar no final:* telefone **fictício fixo** para cada motorista e um campo **"Telefone para contato"** na Nova Viagem para o solicitante?
   - *Ainda a confirmar no final:* (a) vale também para corrida **em rota**? (b) o pedido de cancelamento pede **motivo escrito** e gera **notificação** no site para o outro lado?
8. **[ADIADO — fica para mais à frente, decisão do autor em 15/12/2026; não entra no pacote atual] Cadastro de usuários pelo gestor.** Uma tela onde o **gestor geral cadastra quem vai usar a plataforma** (nome, telefone…) e **marca quem é motorista**. Substitui a lista fixa de motoristas (`MOTORISTAS_SEED`) e alimenta o campo "Responsável pela viagem" e os telefones da melhoria 7. *Ainda a confirmar no final:* (a) quais campos (nome, telefone, e-mail, setor, perfil: solicitante / motorista / gestor)? (b) motorista também pode pedir viagens (ser solicitante)? (c) cadastrar junto o **veículo** do motorista (placa → dia do rodízio, capacidade em kg e m³ da melhoria 4)?

## Em discussão (NÃO implementar antes de fechar com o autor)

O autor avisou em 25/11/2026 que parte do fluxo pode ter sido entendida errado e vai trazer ajustes. Antes de mexer, confirmar o entendimento com ele.

**Remanejamento de viagens (ideia do autor, 25/11/2026):**
- Várias pessoas pedem viagens para o mesmo motorista (ex.: Jailson). Ao criar, a agenda e o aviso de "passa do expediente" são **só recomendação**: a viagem pode ser criada mesmo assim.
- Quem decide é o motorista. **Aceitou:** segue normal. **Não aceitou:** depois de criada, o próprio motorista **remaneja para a próxima data**.
- Se a próxima data já estiver **muito cheia**, o sistema avisa o motorista ("haverá muitas viagens nesse dia, deseja incluir?").
- Todo remanejamento gera uma **notificação dentro do site** ("sua viagem foi remanejada para tal data").
- **Quem pode remanejar:** o motorista (porque é ele quem aceita), o gestor geral e o solicitante (ex.: ele não vai poder usar naquele dia). Mais ninguém.
- **Respostas do autor (25/11/2026):**
  - Remanejar pelo motorista **conta como aceite** na nova data.
  - **Notificação:** motorista remanejou → solicitante e gestor; solicitante remanejou → motorista (e gestor); gestor remanejou → motorista e solicitante. O gestor acompanha tudo.
  - Solicitante (ou gestor) remanejou uma viagem já aceita → o motorista **precisa aceitar de novo** a nova data. Ele recebe na hora, mesmo que a corrida ainda não tenha começado, e o **cartão mostra um símbolo fixo e bem visível** (sem piscar) indicando "remanejada, precisa rever", para ele perceber sem abrir nada.
  - **Motivo obrigatório, escrito** (sem opções prontas).
  - O "combo" foi engano: **descartado**.
  - **Em aberto:** se "Remanejar" substitui o "Não consigo" atual ou se os dois convivem (o autor vai pensar).

## Pendências (em ordem de prioridade)

1. ~~Confirmar se o mapa do Roteiro do Dia aparece~~ **Resolvido:** o mapa interno saiu; o roteiro abre no Google Maps.
2. **Revisão de segurança.** O código herdou os mesmos padrões da Requisição de Compras antes da correção: aplicar o mesmo tratamento (ver "Aprendizados" abaixo). Ponto de atenção: textos de usuário (solicitante, responsável, instruções, nome de arquivo) entram na página via `innerHTML`; escapar tudo na exibição, validar tipo de arquivo por extensão, limitar tamanho de texto, e adicionar CSP (liberando só `cdnjs.cloudflare.com`, `router.project-osrm.org`, `viacep.com.br`, `cep.awesomeapi.com.br`, `nominatim.openstreetmap.org` e os tiles).
3. **Mobile em primeiro lugar.** Revisar tudo no celular (iPhone e Android): wizard, lista de viagens, detalhe, mapa. Considerar uma tela própria "Minhas corridas" para o motorista, com a próxima parada em destaque e botões grandes (abrir no Waze/Google Maps, ligar, marcar chegada e concluída).
4. ~~Neutralizar a marca~~ **Feito:** o nome da empresa foi removido (marca "ER / Entregas / Protótipo de portfólio", chaves de localStorage `suprimentos-demo-entregas-...`, "Escritório central", menu lateral só com este módulo). Falta revisar se os endereços e nomes de exemplo (`LOCAIS_SEED`, viagens de exemplo) são todos fictícios.
5. **README.md** em português, no mesmo molde da Requisição de Compras: problema, o que faz, o que ainda é protótipo, decisões técnicas, como rodar, próximos passos, autor.
6. **SEGURANCA.md** com achados e checklist de implantação.
7. Idéias futuras: status da viagem pelo motorista (a caminho, coletado, entregue) com comprovação por foto/assinatura, histórico por viagem, notificação ao solicitante.

## Aprendizados do outro módulo (reaproveitar)

O repositório irmão `requisicao-de-compras` (github.com/erickea888/requisicao-de-compras) já passou por esses ajustes; copie as soluções:

- **Layout responsivo em arquivo único** com `@media (max-width:700px)`: tabela vira cartões em CSS grid, filtros recolhíveis, detalhe em tela cheia, alvos de toque de 44 px, campos de 16 px.
- **iPhone:** usar `dvh` em vez de `vh` (a barra do Safari cobria o botão do rodapé); travar a rolagem da página de trás enquanto um detalhe/janela está aberto (`body` com `position:fixed` e guardar a posição); `overscroll-behavior:contain` no corpo rolável; barra fixa de ação com `position:sticky; bottom:0`.
- **Segurança:** função `escapeHtml` (escapa `& < > " '`) usada na exibição de todo texto de usuário; `urlSegura` que só aceita `blob:`; lista de extensões permitidas conferida em JavaScript; `maxLength` nos campos; CSP por `<meta>`; sem escape na gravação (escapar só ao exibir, para não duplicar).
- **Testes sem navegador:** extrair o `<script>`, `node --check`, e rodar no jsdom com ataques de exemplo (`<img src=x onerror=...>` em todos os campos) conferindo que nada executa.
- **Geração de planilha .xlsx sem biblioteca** (zip em JavaScript puro) existe lá e pode servir se este módulo precisar exportar viagens.
- Dados de exemplo **determinísticos** (sem `Math.random`), para a demonstração ser igual a cada carregamento.

## Como rodar e testar

Abra o `index.html` no navegador (precisa de internet para o mapa, o CEP e a rota). Para publicar de graça: GitHub Pages (Settings → Pages → Deploy from a branch → main / root). Atenção: em repositório privado o Pages pode exigir plano pago; para mostrar ao engenheiro, enquanto estiver privado, basta ele clonar ou abrir o arquivo.

Teste básico: criar viagem pelo wizard (testar CEP real, p. ex. 01310-100), adicionar uma parada intermediária, concluir e clicar em "Roteiro do Dia ↗" (abre o Google Maps).

## Regras de trabalho com o autor

- Responder em português, com linguagem simples; o autor não é programador de formação.
- Antes de mudar visual, preservar as cores atuais (ele pediu isso explicitamente no outro módulo).
- Explicar escolhas em poucas linhas e mostrar o resultado; confirmar com ele pontos de produto (fluxo, regras) em vez de decidir sozinho.
