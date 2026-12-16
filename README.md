# Entregas e Retiradas

Protótipo navegável de um módulo de logística: quem precisa levar ou buscar material (obras, manutenção, administrativo) cadastra uma **viagem** com as paradas, e o motorista executa a corrida pelo celular, com roteiro do dia e mapa.

**Demonstração:** https://erickea888.github.io/entregas-e-retiradas/

> Todos os dados exibidos são **fictícios**, criados só para demonstrar o fluxo. Não há backend: o estado vive na página e some ao recarregar.

## O problema

Pedidos de entrega e retirada costumam chegar ao motorista por mensagem, ligação ou papel: falta o endereço completo, ninguém sabe a ordem das paradas, o que deve ser feito em cada local nem em que pé está cada corrida. Este módulo concentra tudo em um lugar: a viagem tem endereços completos, instruções e anexos por parada, status claro e um roteiro do dia que mostra ao motorista a sequência e o caminho.

## O que o protótipo faz

- **Nova viagem em uma tela só:** dados da viagem (solicitante, setor, data, nº do projeto opcional e motorista responsável), **endereço de origem** (onde retirar) e **endereço de entrega** (destino). O solicitante escreve os endereços; se souber o **CEP**, rua, bairro, cidade e estado são preenchidos sozinhos. O que faltar fica marcado em vermelho.
- **Agenda do motorista ao pedir:** ao escolher o motorista e a data, a tela mostra quantas corridas ele já tem, os km e o término previsto (saída às 08:00, com 1h de almoço), com alerta se passar do expediente. Às **quartas-feiras** considera o **rodízio de São Paulo**: paradas no centro expandido só entre 10:00 e 17:00. Se ele já vai ao mesmo endereço nesse dia, aparece um aviso (quem decide se leva junto é o motorista). Campo opcional de **tamanho da carga**.
- **Prioridade, horário e carga:** cada viagem tem prioridade (🔴 Urgente, 🟠 Alta, 🔵 Normal, ⚪ Baixa, com explicação no ⓘ), horário combinado opcional ("chegar na retirada até") e, em cada endereço de retirada, a carga em **peso (kg)** e **volume (m³)** e se precisa de 2 pessoas. A prioridade e o horário mudam a ordem do roteiro, e os selos aparecem nos cards (urgente com borda vermelha).
- **Estimativa que aprende:** o motorista marca **Cheguei** e depois **Finalizar** com **foto obrigatória**; o tempo no local fica guardado por endereço, e a média entra na estimativa das próximas viagens. Lembretes avisam o motorista que está parado há muito tempo sem finalizar.
- **Sugestão de trajeto do dia (gestor):** consulta tempos e distâncias pelas ruas e sugere a ordem que economiza mais tempo, mostrando o ganho em minutos e km. O gestor aplica, e o motorista recebe o aviso da nova ordem; corrida em andamento não muda.
- **Cancelamento combinado:** depois que o motorista aceita, quem quer cancelar (solicitante ou motorista) faz um pedido e vê o telefone do outro para ligar; o cancelamento só acontece quando o outro aceita. O gestor pode cancelar direto.
- **Paradas no caminho:** o botão "Adicionar parada no caminho" inclui locais entre a origem e a entrega, para o motorista passar por vários pontos na mesma corrida.
- **Instruções e anexos em cada parada** (o que fazer, ligar antes, pedido de compra, fotos), que o motorista vê ao abrir a corrida. Anexos múltiplos, até 5 MB por arquivo.
- **Roteiro do Dia no Google Maps:** o botão "Roteiro do Dia ↗" abre o Google Maps com a saída da base do motorista e todas as paradas do dia na ordem do roteiro (retiradas antes das entregas). Se mais de um motorista tem viagens no dia, uma janelinha deixa escolher qual.
- **Painel de quem pede:** resumo no topo com quadros clicáveis (Aguardando motorista, Aceitas, Em rota, Concluídas), lista agrupada por data (Hoje, Próximos dias, Dias anteriores) e botão **Minhas viagens**.
- **Andamento claro:** um status só, com barra de progresso: Aguardando motorista → Aceita → Em rota (parada X de Y) → Concluída, além do histórico de quem mudou e quando.
- **Aviso de motorista não cadastrado:** se o responsável digitado não é um motorista cadastrado, a viagem aparece em vermelho, porque ninguém vai recebê-la.
- **Minhas corridas (motorista):** tela pensada para o celular na rua. A corrida atual vem no topo com o endereço em letra grande e um botão **Navegar** (lembra se o motorista usa Google Maps ou Waze). A próxima ação fica fixa embaixo, onde o polegar alcança: aceitar, iniciar rota, "Cheguei" e concluir. Para cada corrida nova ele responde **Aceitar**, **Aceitar com ajudante** ou **Não consigo** (com motivo pronto, como "veículo cheio"); a recusa volta para quem pediu decidir. Corridas que chegam com a tela aberta aparecem com aviso 🔔. Em cada parada o motorista confirma o que fez (material coletado ou entregue), com **nome de quem recebeu**, foto e observação, que viram comprovante para quem pediu.
- **Relatório em PDF da viagem concluída:** quem pediu baixa pelo detalhe da viagem e o motorista pelo cartão da corrida concluída. Traz endereços, horários, quem recebeu, tempo total, distância percorrida (útil para controle de custo), as **fotos da retirada e da entrega** e o histórico, pronto para compartilhar com pessoas de fora.
- **Duas visões:** lista e Kanban com arrastar e soltar entre os status (só o gestor geral arrasta).
- **Regra de permissão:** pelo painel, só o gestor geral muda o status. Depois que a viagem está em rota, só o motorista dela ou o gestor pode concluir, porque é ele quem está executando o serviço. Quem pediu pode editar ou **cancelar com motivo** enquanto a viagem está pendente (o motorista recebe o aviso); excluir de vez é só para o gestor.
- **Detalhe da viagem** em gaveta lateral, com o percurso completo, instruções, anexos e histórico.
- **Editar, duplicar, cancelar e excluir** viagens, com confirmação, pelo menu "⋮" de cada linha ou card (cada um conforme a permissão).
- **Filtros** por status, setor e responsável, busca livre (solicitante, projeto, origem, destino) e tema claro/escuro.
- **Pensado para o celular:** o motorista é o usuário principal, então os botões têm toque grande e os campos não provocam zoom no iPhone.

## O que ainda é protótipo

| Hoje | Para produção |
| --- | --- |
| Sem login: o usuário se identifica por um campo de nome | Login por e-mail e senha (Firebase Authentication) |
| Dados fixos de exemplo na própria página | Banco compartilhado (Cloud Firestore) |
| Anexos em memória, somem ao recarregar | Armazenamento de arquivos (Cloud Storage) |
| Mapa, rota e CEP por serviços públicos e gratuitos de demonstração | Serviço contratado de mapa e roteirização, com chave de API |
| Rota sem trânsito em tempo real e base fixa do motorista | Rota com trânsito e localização real do motorista |

## Decisões técnicas

- **Arquivo único em HTML, CSS e JavaScript puros**, sem build. Abre com duplo clique e publica em qualquer hospedagem estática. Não há biblioteca externa carregada na abertura; o gerador de PDF (jsPDF) só é baixado quando alguém pede um relatório.
- **CEP pelo ViaCEP**, com a AwesomeAPI como alternativa quando o primeiro falha; o **Nominatim** (OpenStreetMap) completa as coordenadas quando o CEP não as traz.
- **Roteiro no Google Maps por link**, sem chave de API nem custo: o próprio Google mostra trajeto, trânsito e tempo. A ordem das paradas é calculada no app (vizinho mais próximo, retirada antes da entrega). A distância do relatório usa o OSRM (serviço público), com estimativa em linha reta se ele estiver fora do ar.
- **Dados de exemplo determinísticos** (sem sorteio), para a demonstração ser idêntica a cada carregamento.
- **Mesmo visual da [Requisição de Compras](https://github.com/erickea888/requisicao-de-compras)** (cores, cartões, gaveta de detalhe), para os módulos parecerem um só sistema.

## Como rodar

Baixe o `index.html` e abra no navegador. Não há instalação. É preciso internet para o mapa, a rota e a busca de CEP.

Teste rápido: crie uma viagem (escreva os endereços ou use um CEP real, por exemplo 01310-100), adicione uma parada no caminho, crie a viagem e depois entre em "Minhas corridas" como o motorista escolhido.

## Próximos passos

- Botão "Ligar" e "Recusar corrida" na tela do motorista.
- Assinatura de quem recebeu na tela do celular.
- Notificação ao solicitante quando a viagem mudar de status.
- Revisão de segurança, no mesmo padrão da Requisição de Compras.
- Login e banco de dados reais (Firebase).

## Autor

Erick Rodrigues · [github.com/erickea888](https://github.com/erickea888)
