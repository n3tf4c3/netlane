# NetLane

Aplicação Windows em evolução para diagnóstico de rede com IA. O monitor de
conexões e a seleção de saída por executável continuam como ferramentas do produto.

A [ampliação definida em 10/10/2026](docs/diagnostico-rede-ia.md) prevê captura de
pacotes, importação/exportação PCAP e PCAPNG, investigação com **Codex como agente
principal**, Claude e Gemini como alternativas opcionais, e relatórios baseados
em evidências. A primeira implementação já permite
importar e analisar PCAP/PCAPNG na prévia Rust, comparar uma referência e conversar
com Codex após revisar o contexto. Captura Windows com Npcap e rotação tem
implementação inicial, validada com fonte fictícia. Exportação de amostras em
PCAP/PCAPNG e rascunhos locais Markdown/HTML estão disponíveis na prévia.

## Estado atual

**Diagnóstico iniciado — 2026-10-10:** nova identidade aplicada à GUI, executáveis
e bandeja Rust. Tela **Pacotes** com importação local PCAP/PCAPNG, SHA-256, busca,
uma tabela virtualizada inspirada no termIAX, detalhes e RAW opcional. A análise
percorre o dump inteiro em segundo plano, retendo até 512 amostras de 2 KiB,
com limites de 64 GiB/100 milhões de registros. A inspeção permanece
em memória, preserva o original e informa os limites. `--demo` usa
somente o exemplo fictício. [Escopo e próximos passos](docs/diagnostico-rede-ia.md#primeira-implementação).
O programa .NET instalado permanece independente desta prévia.

**Contexto para Codex — 2026-10-10:** selecione um pacote em **Pacotes** e clique
**Preparar para Codex**. A tela **Codex** reúne até 16 pacotes da mesma captura,
problema e pergunta; **Revisar contexto** mostra o texto completo e **Copiar para
Codex** permite levá-lo à sua conversa. Metadados incluem endereços e portas;
bytes dos pacotes e caminho do arquivo não são anexados. A verificação optativa
de metadados do App Server usa um perfil próprio. **Conectar Codex** oferece
login ChatGPT, modelos, envio explícito, resposta progressiva e cancelamento em
outra ponte isolada, adaptada do termIAX, com catálogo sem ferramentas e CLI
0.162.0. A prova nativa não usou conta ou inferência; esse QA real ainda falta.
Veja [validação e limites](docs/diagnostico-rede-ia.md#contexto-para-codex).

**Referência de captura — 2026-10-10:** **Usar como referência** permite comparar
volume, proporção de TCP RST e destinos novos. Os totais incluem todos os pacotes;
a busca da tabela consulta as amostras. Achados têm hash/números dos pacotes e
limiares explícitos. **Captura longa** oferece interface, BPF, disco/duração,
segmentos PCAP e análise em paralelo com filas limitadas. A prova usa uma fonte
fictícia; Npcap real e coletas de muitas horas ainda precisam de QA.
[Reaproveitamento do termIAX](docs/reaproveitamento-termiax.md).

**Exportação e relatórios — 2026-10-10:** em **Pacotes**, exporte o pacote
selecionado ou as amostras da busca para uma pasta nova, com hash e mapeamento
dos números no original. Os bytes retidos podem ser menores que o caplen de
origem; o recibo informa a redução. Em **Codex**, revise o contexto e use
**Exportar relatório local** sem conectar uma conta, ou **Exportar resposta e
contexto** após encerrar o turno. Markdown, HTML, JSON e hashes mantêm a pergunta,
modelo e evidências do envio; referências inválidas bloqueiam a resposta.
Os arquivos incluem endereços e textos selecionados, e precisam de revisão
antes de compartilhar. Cópia integral do original, investigação reabrível e PDF
continuam pendentes. [Procedimento e limites](docs/diagnostico-rede-ia.md#exportação-e-relatórios-locais).

**QA Rust no Sandbox — 2026-10-10:** instalação limpa, UI em demonstração,
reinstalação da mesma versão e remoção concluídas, com payload/dados fictícios
conferidos por hash. A acentuação do nome no registro foi corrigida e os quatro
fluxos foram repetidos com o novo pacote: 710 hashes íntegros, saída normal e
dados fictícios preservados. Sandbox encerrado e host/.NET preservados. Usuário
comum, upgrade entre versões, assistente/cancelamento, rede real e demais gates
continuam pendentes. Veja a
[correção e os resultados](docs/qa-sandbox-rust-utf8-2026-10-10.md).

**Empacotamento Rust — 2026-10-10:** instalador local por usuário preparado,
com pasta/registro próprios, upgrade/remoção por lista compilada e inventário de
licenças transitivas. Preserva a instalação .NET e os perfis. Compilação/extração
estáticas não aprovam instalação real nem distribuição. Veja o
[procedimento e os gates](docs/instalador-rust.md).

**Conexão padrão em Rust — 2026-10-10:** seleção de cabo/Wi-Fi, confirmação,
Aplicar e restauração da configuração anterior no painel GPUI. Recuperação
atômica antes do UAC, proteção contra mudanças externas e reversão de falhas
portadas. Validação local com métricas simuladas; nenhuma troca real de rede.
Veja a [implementação e os limites](docs/migracao-rust.md#conexão-padrão-2026-10-10).

**Qualidade por conexão em Rust — 2026-10-10:** controles manuais de Ping/HTTPS,
balão de latência por placa, classificação e detalhes, com resultados somente em
memória. Backend Windows portado; validação local com simulações, sem sondagens
reais. A demonstração identifica os valores fictícios. Veja os limites e gates
na [migração](docs/migracao-rust.md#qualidade-por-conexão-2026-10-10).

**Migração Rust/GPUI iniciada — 2026-10-09:** nova arquitetura em quatro crates,
painel no estilo do termIAX, 13 temas claros/escuros, fonte/densidade configuráveis
e importação explícita de regras para perfil separado. Consulte a
[prévia, arquitetura e gates da migração](docs/migracao-rust.md). A implementação
.NET e o instalador permanecem referências até concluir a equivalência e o QA
do port; os registros seguintes descrevem a linha .NET.

**Bandeja Rust portada — 2026-10-10:** X e Minimizar preservam a mesma janela e
as edições; Sair aguarda limpeza e reconfirma alterações. Inicialização opcional
preparada para pacote Rust instalado, desligada em prévias. Validação local em
demonstração, sem roteamento ou alteração da inicialização real.

**Ícones dos aplicativos em Rust — 2026-10-10:** Regras e Conexões compartilham
ícones nativos de executáveis locais, com leitura em segundo plano, cache limitado
e marcador padrão para arquivos ausentes ou caminhos indisponíveis. Validação
local: 36 testes Rust e 14 capturas GPUI, incluindo janela mínima e fallback.

**Marco da 0.3.4 — 2026-10-01:** usuário confirmou os ícones e enviou captura do NetLane.UI **Ativado** em Aplicativos → Inicialização. Leitura do registro confirma o comando esperado do pacote instalado. [Inicialização e ícones](docs/inicializacao-e-icones.md#confirmações-do-usuário--2026-10-01) registrados como confirmação do usuário e leitura local, sem prova de logon real. O usuário não pode reiniciar agora e informará o resultado depois. Solicitado **“salve no ai-memory, commit e push”**: este marco reúne fontes, testes e documentação da 0.3.4, incluindo a instalação aprovada sobre a 0.3.3. Binários, recibos, perfis, regras reais e guias/configurações locais preexistentes ficam fora do Git. Continuidade durável no escopo default/netlane, página notes/netlane-0-3-4-instalado-2026-10-01.md; conferir o hash efetivo no Git. Restam logon real, limpeza de autorun na desinstalação e demais ensaios de rede/instalador antes de uma versão estável. Registros abaixo são históricos.

**Prévia 0.3.4 instalada — 2026-09-30 às 23:53 (America/Cuiaba):** após “vamos seguir” e “fechado”, [atualização sobre a 0.3.3](docs/instalador-local.md) concluída com UAC/assistente manual, retorno 0 e StageVerified=true. Registro, atalho, ícone e 758 hashes do inventário conferidos; cinco arquivos do perfil copiados/preservados, rede/DNS/IPv6/autostart e 17 arquivos protegidos iguais, Defender ativo. Wi-Fi continua prioritária (5 / Ethernet 55); nenhuma entrada de inicialização criada. [Ícones e opção Iniciar com o Windows](docs/inicializacao-e-icones.md) disponíveis para QA pela UI instalada; marcar/desmarcar, logon real e limpeza da entrada pelo desinstalador ainda pendentes. Código local após 7c27738, sem novo commit/push. Registros abaixo são históricos.

**Prévia 0.3.4 preparada localmente — 2026-09-30:** [inicialização opcional com o Windows e ícones dos aplicativos](docs/inicializacao-e-icones.md) implementados após “vamos seguir o recomendado”. A opção fica na lateral, começa desativada e abre o painel na bandeja no logon; serviço e qualidade continuam manuais. Ícones em Regras/Conexões lidos em segundo plano, com fallback e cache limitado. **283 testes aprovados**, renderizações revisadas e instalador validado estaticamente: preview-20260930-startup-icons, SHA-256 4468E105CCAEB4EC09FCA23A614E158183476B5ED32AED12642AB8390F88604B. Perfil, regras, Run, interfaces/IPv6 e executável instalado preservados. **0.3.3 continua instalada**; atualização e login real aguardam a próxima etapa. Alterações locais após 7c27738, sem novo commit/push. Registros abaixo são históricos.

**Marco de versionamento — 2026-09-30:** após validar a prévia instalada **0.3.3**, o usuário solicitou **“salve no ai-memory, commit e push”**. Este marco reúne a [escolha da conexão padrão IPv4](docs/conexao-padrao.md), [X para bandeja e ícone do aplicativo](docs/bandeja-windows.md) e [qualidade por conexão](docs/qualidade-conexao.md), com código, testes, scripts, ícone fonte e documentação. Os **270 testes de produção aprovados** pertencem à preparação validada; instaladores, recibos, perfis, regras reais e configuração local do ai-memory ficam fora do Git. Para retomar, ler [a continuidade](docs/continuidade-2026-09-10.md); o hash efetivo deste marco deve ser conferido no Git. Suporte e demais ensaios continuam pendentes. Entradas abaixo são históricas.

**Prévia 0.3.3 validada pelo usuário em 2026-09-30 às 22:41 (America/Cuiaba):** confirmação **“Testado e validado”** após a orientação Visão geral → Qualidade → Iniciar. [Validação registrada](docs/qualidade-conexao.md#confirmação-do-usuário--2026-09-30), como relato do usuário, sem novos cliques automatizados ou captura de amostras. Leitura seguinte confirma 0.3.3 instalada, processo da UI presente e nenhum serviço; quatro arquivos anteriores do perfil preservados, `quality-settings.json` criado e interfaces iguais, **Wi-Fi 5 / Ethernet 55**. Rodada de qualidade concluída. Alterações locais, sem commit/push; demais testes de rede/instalador e suporte continuam pendentes para outra rodada. Registros abaixo são históricos.

**Prévia 0.3.3 instalada em 2026-09-30 às 22:27 (America/Cuiaba):** após autorização **“vamos remover a 0.3.2 e instalar a 0.3.3”**, [remoção e instalação concluídas](docs/instalador-local.md#remoção-da-032-e-instalação-da-033--2026-09-30) com UAC manual. `StageVerified=true` nas duas etapas e `SequenceVerified=true`; registro/atalho corretos, **758 hashes iguais**, 760 arquivos esperados e logo extraído da UI instalada igual ao original. Quatro arquivos do perfil preservados e copiados por hash; rede/DNS/IPv6, autostart e Defender conferidos iguais. Wi-Fi continua prioritária (**5 / Ethernet 55**), nenhum processo NetLane restante. [Qualidade por conexão](docs/qualidade-conexao.md) disponível na Visão geral, desativada até clicar em Iniciar. QA pela UI instalada ainda não acompanhado; 270 testes, capturas e ensaio das APIs pertencem à preparação. Sem commit/push; suporte adiado. Registros abaixo são históricos.

**Prévia 0.3.3 pronta localmente — 2026-09-30:** [qualidade da conexão](docs/qualidade-conexao.md) com ativação manual, ping IPv4 ou HTTPS, testes separados por placa e balão de latência sobre o ícone, seguindo a referência visual do usuário. Tooltip com ping médio, último ping, perda de sondagens/falhas HTTPS e jitter. **270 testes aprovados**, imagens conferidas e instalador final `preview-20260930-connection-quality-v2` validado estaticamente: 759 arquivos, sem perfil/regras reais, ícone igual ao logo. SHA-256 `32EBFF173870A026EE3D079C7AE3A52961038129FD801659E68A7CD8F15FB560`. Ensaio real das APIs: cinco tentativas por modo/placa, todas com resposta; ping médio Ethernet **29,2 ms** / Wi-Fi **52,6 ms**. Perfil, métricas/rotas, bindings IPv6 e Defender conferidos iguais; nenhuma troca de prioridade. A **0.3.2 permanece instalada**, aguardando autorização específica para atualizar e QA pela UI instalada. Build, testes, imagens e recibos em `artifacts/connection-quality-20260930/`. Sem instalar, commit/push ou envio ao suporte. Registros abaixo são históricos.

**Prévia 0.3.2 instalada e testada em 2026-09-30:** [upgrade concluído às 21:19](docs/instalador-local.md#atualização-para-a-032--2026-09-30), registro/atalho corretos, 758 hashes iguais e ícone do executável correspondente ao logo. Às 21:25 o usuário confirmou **“testado, tudo certo”** após a orientação X → bandeja, reabrir pelo ícone e Sair. Perfil e interfaces conferidos iguais após o teste; UI instalada aberta/respondendo na leitura seguinte, sem serviço. Confirmação dos cliques é relato do usuário, sem acompanhamento do código de saída. Wi-Fi continua prioritária, **5 / Ethernet 55**. [Resultado e limites](docs/bandeja-windows.md#confirmação-do-usuário--2026-09-30). Restam restauração/reboot da conexão padrão, convivência com tráfego por app e etapas de publicação; sem commit/push. Registros abaixo são históricos.

**Troca da conexão padrão exercitada pelo usuário em 2026-09-30:** [dois `tracert` chegaram a 8.8.8.8 por gateways distintos](docs/conexao-padrao.md#troca-real-exercitada-pelo-usuário--2026-09-30). Leitura às 18:49 confirma **Wi-Fi 5 / Ethernet 55**, ambas em modo manual, Wi-Fi prioritária e nenhum processo NetLane aberto. Registro de recuperação guarda os valores automáticos originais 35/25; regras e IPv6 preservados. Restauração e reboot ainda não verificados. Nenhuma alteração de rede emitida pelo agente nesta conferência; registros abaixo são históricos.

**Prévia 0.3.1 instalada em 2026-09-30 às 18:19:** [0.3.0 removida e 0.3.1 instalada com UAC manual](docs/instalador-local.md#remoção-da-030-e-instalação-da-031--2026-09-30), após autorização específica. Registro e atalho corretos, 758 hashes do inventário conferidos e perfil/backup preservados. Defender ativo; campos de rede e autostart iguais nas duas etapas. Inclui [Conexão padrão — cabo ou Wi-Fi](docs/conexao-padrao.md) na Visão geral, com Aplicar e restauração via UAC. A rede permanece Ethernet 25 / Wi-Fi 35 em automático; troca real e restauração ainda não ensaiadas. Nenhum processo NetLane restante na conclusão, sem commit/push. Os registros seguintes preservam o histórico da versão anterior.

**Desinstalação/reinstalação concluída em 2026-09-30 às 16:56:** [mesma prévia 0.3.0 removida e reinstalada com UAC manual](docs/instalador-local.md#desinstalação-e-reinstalação-preservando-o-perfil--2026-09-30). Perfil e backup preservados por hash; 757 arquivos do inventário reinstalados sem divergência, atalho e registro corretos. Defender ativo e campos de rede conferidos iguais nas duas etapas. Painel reinstalado abriu pelo atalho sem elevação; fechamento final em conferência. Cancelamento, demais guardas, atualização entre versões, assinatura/distribuição e QA completo permanecem pendentes. Serviço parado; registros locais, sem commit/push. Os estados seguintes são históricos.

**QA retomado em 2026-09-30:** Defender ativo após a remoção da McAfee informada pelo usuário. [Recusa inicial com painel aberto](docs/instalador-local.md#recusa-inicial-com-painel-real-aberto--2026-09-30) **2**, fechamento normal posterior **0**; confirmação visual do aviso pendente. Usuário confirmou [instalação concluída da prévia 0.3.0](docs/instalador-local.md#instalação-observada-na-abertura-seguinte--2026-09-30), 757 arquivos inventariados íntegros; cancelamento não exercitado. [UI instalada abriu pelo atalho sem elevação e fechou normalmente](docs/instalador-local.md#abertura-da-ui-instalada-pelo-atalho--2026-09-30). O [ciclo de persistência pela UI no perfil foi concluído](docs/instalador-local.md#persistência-no-perfil--2026-09-30): regra temporária `curl.exe`, Automático/desabilitada, salva, recarregada e removida; lista principal vazia, backup idêntico à versão de QA anterior. Programa, checkout e recibos preservados. Métrica automática da Wi-Fi variou **40 → 35** durante o salvamento, com políticas de rota/IPv6 iguais; comparação integral da rede permanece **false** nesse recibo. Na remoção da regra, a rede conferida ficou igual. Demais guardas, atualização/remoção do programa e distribuição seguem pendentes. Auxiliar bloqueado e instalador não foram recompilados/restaurados; suporte adiado pelo usuário. Registros locais, sem commit/push. Entradas abaixo são históricas.

**Detecção identificada em 2026-09-14 às 18:25 (America/Cuiaba):** a [consulta somente leitura ao log da McAfee](docs/instalador-local.md#identificação-da-detecção-no-log-da-mcafee--2026-09-14) encontrou `ti!B50CBFE4C7E2`, resultado `infection quarantined`, para o nome e hash exatos do auxiliar bloqueado. O evento é de 17:18:51; a captura da interface deixou de ser necessária para identificar a detecção. Isso não confirma malware nem falso positivo. Rascunho de resposta atualizado localmente, sem envio; próximo passo é encaminhar o registro ao fornecedor. Auxiliar continua ausente, sem restauração, recriação ou nova execução; instalador segue sem abertura. Sem novo commit/push.

**QA interrompido em 2026-09-14 às 17:18 (America/Cuiaba):** o Windows [bloqueou o novo auxiliar do ensaio interativo](docs/instalador-local.md#bloqueio-do-auxiliar-interativo--2026-09-14) como vírus/software possivelmente indesejado, antes de ele iniciar. **O instalador não foi aberto e nenhum UAC foi solicitado.** Uma tentativa, sem repetição; auxiliar indisponível no caminho ao final, sem restauração/recriação. Instalador, regras e demais arquivos preservados; nenhum processo restante. Próximo passo: obter os detalhes da nova detecção, sem criar exceções. A aprovação anterior do ZIP pela McAfee refere-se a outra amostra. O resultado abaixo do detector isolado permanece válido, mas não valida as guardas integradas. Registros desta tentativa somente locais, sem novo commit/push.

**Validação em 2026-09-14 às 12:50 (America/Cuiaba):** o [detector separado passou no ensaio de processo presente e encerrado](docs/instalador-local.md#detecção-isolada-com-processo-presente-e-encerrado--2026-09-14): retornou **2** enquanto a fixture `NetLane.GuardFixture.exe` estava aberta e **0** após ela encerrar sozinha. Mesmo verificador já aprovado no cenário inicial sem processos, sem recompilá-lo. Proteção reportada saudável; hashes da amostra original, ZIP, instalador, regras, fontes e recibos anteriores preservados; nenhum processo restante. **Ainda falta validar as guardas dentro do instalador**, incluindo os demais cenários de instalação/remoção e outras sessões. Sem painel, serviço, instalação, alteração de proteção/política de scripts ou novo commit/push nesta rodada. Não há liberação presumida da McAfee para os novos hashes.

**Diagnóstico anterior em 2026-09-14:** a [inspeção estática da amostra original](docs/instalador-local.md#diagnóstico-do-código-3--2026-09-14) confirmou leitura tardia de `GetLastError`, defeito que pode explicar o retorno 3. O código atual já captura o erro imediatamente com `?e` e não precisou de alteração. Uma consulta complementar x86 foi recusada pela política de scripts do PowerShell, mantida sem alteração. A compilação e o teste separados foram autorizados posteriormente, com o resultado acima; a amostra original não foi substituída.

**Reteste anterior em 2026-09-14:** o usuário apresentou e-mail da McAfee informando que o ZIP submetido foi incluído na lista de permitidos. No [reteste autorizado da amostra original](docs/instalador-local.md#resposta-da-mcafee-e-reteste-original--2026-09-14), o verificador iniciou sem o bloqueio anterior, mas encerrou com **código 3**, indicando que não conseguiu concluir a verificação de processos. Proteção reportada saudável pela Central de Segurança antes/depois, hashes preservados e nenhum processo restante. **Essa amostra não passou na validação funcional.** Sem recompilação, execução do instalador, início de serviço ou novo commit/push naquela rodada.

Em **2026-09-13**, a [preparação do instalador local x64](docs/instalador-local.md) foi implementada: pacote self-contained, programa/dados separados, exclusão de regras locais e **336/336 testes** aprovados. Instalador gerado e conferido por extração, **não instalado nem assinado**. As guardas de instalação/remoção ainda não têm validação runtime completa. O versionamento desta preparação não libera a execução ou distribuição dos binários; nenhum ensaio de rede foi retomado.

Revalidação para o commit/push autorizado em **2026-09-13**: Release da solução com **0 avisos/erros**, **336/336 testes reexecutados** (224 + 75 + 37) e onze scripts PowerShell sem erros de sintaxe. Evidências locais em `artifacts/prepublish-installer-20260913T141340Z/`, fora do commit. Instalador e ZIP de análise mantiveram os hashes anteriores; não foram recompilados ou executados. Nenhum processo NetLane restante na conferência final dos testes. Não há workflow de CI configurado; os resultados são locais.

Ensaio mais recente concluído em **2026-09-12 às 07:56:33**: [continuidade com painel na bandeja](docs/ensaio-bandeja-roteamento.md#resultado-completo-da-rodada-de-30-minutos), com regra isolada. Seis conexões novas confirmaram Ethernet → Wi-Fi com janela visível/oculta/restaurada → Ethernet após parada. Mesma janela/serviço, fechamento normal, opções temporárias restauradas, rede/regras preservadas e nenhum processo do ensaio restante. Limite da prova: handshakes QUIC/IPv4 do probe, não transferência sustentada nem aplicativos reais.

Rodada com limite de **30 minutos**, encerrada manualmente após cerca de **9 min 31 s** de serviço. Build v2 sem avisos/erros, **37 + 75 testes** reexecutados; os **216 testes** de produção passaram no build anterior deste ciclo, antes da adição de recibos de diagnóstico. A primeira rodada parcial e a preparação recusada foram preservadas. O instalador era a próxima etapa dessa rodada; sua preparação está registrada acima. Instalação, assinatura, distribuição e publicação continuam separadas.

Revalidação para o commit/push solicitado em **2026-09-12**, antes do instalador: **328/328 testes locais** (216 de produção + 75 de QUIC + 37 do host de bandeja), build Release da solução sem avisos/erros e host de fechamento compilado/conferido com `--check`. Sete scripts PowerShell sem erros de sintaxe. Evidências separadas em `artifacts/prepublish-20260912T1216/`; nenhum ensaio elevado foi repetido. O repositório não possui workflow de CI configurado nesta conferência.

- Monitor de adaptadores, processos conhecidos e conexões TCP/UDP IPv4.
- Serviço com políticas em JSON e roteamento por AppId/LUID usando a API nativa `FwpmConnectionPolicyAdd0` (IPv4/IPv6), sem driver próprio.
- Fase 3 em andamento: [interface WPF renovada](docs/interface-desktop.md), com navegação lateral, cartões de conexão, editor de regras e diagnóstico do serviço. Inclui pesquisa, habilitação e persistência com backup.
- [Controle de sessão pelo painel](docs/controle-servico.md): iniciar, parar e reiniciar com UAC e canal local autenticado. Sem instalação permanente; a sessão termina ao fechar a janela. O [ciclo real iniciar → reiniciar → parar](docs/testes-recuperacao.md) foi validado com restauração das opções temporárias e preservação de regras, rotas e métricas.
- [Bandeja do Windows](docs/bandeja-windows.md): X e minimizar escondem o painel sem encerrar a sessão na correção para a prévia 0.3.2; o ícone permite abrir, consultar diagnóstico e acessar os mesmos controles do serviço. **Sair** mantém o encerramento seguro. A 0.3.1 instalada ainda encerra pelo X. Ícone, menu e uso básico anterior de minimizar/restaurar confirmados pelo usuário; os limites da revisão estão registrados.
- [Recuperação após perda da Wi-Fi](docs/testes-recuperacao.md#perda-e-retorno-da-wi-fi--concluído-com-limpeza-final): retirada e reaplicação da política observadas, com nova conexão TCP/IPv4 do OneDrive na Wi-Fi e limpeza final confirmada. As 18 verificações passaram; uma variação da métrica automática anterior à interrupção está registrada no relatório.
- [Suspensão/retomada](docs/testes-recuperacao.md#conclusão-da-suspensãoretomada-e-limpeza-final): ciclo real concluído na mesma sessão, com novas conexões TCP/IPv4 do OneDrive na Wi-Fi, Conexões conferida antes/depois e parada normal com restauração verificada. **28 verificações aprovadas**, sem alteração das regras, endereços, rotas padrão ou métricas em relação à referência deste ciclo.
- Painel de consumo por interface: download/upload em Mbps, gráfico de 60 segundos e volume recebido/enviado/total durante a medição.
- [Conexões de apps](docs/conexoes-por-processo.md): aplicativo/PID, regra configurada e interface/IP local observados nas conexões TCP/IPv4 estabelecidas. Coleta somente leitura, sem elevação e independente do serviço.
- [Ensaio QUIC/IPv4 isolado](docs/ensaio-quic-ipv4.md): suporte, baseline e sequência elevada Ethernet → Wi-Fi → controle Ethernet verificados com processos novos, ALPN `h3` e IP local observado. Autorização/UAC manual, regras reais preservadas e limpeza confirmada em 33 verificações independentes. Limite: handshake do executável de prova, não download HTTP/3 ou QUIC de aplicativos reais. Sem ativar IPv6 ou iniciar o serviço comum.
- [Concorrência QUIC/IPv4](docs/ensaio-quic-concorrente.md): dois executáveis isolados com conexões sobrepostas, regras Ethernet/Wi-Fi independentes e inversão das rotas, seguidas de retorno ao controle e limpeza. 75 testes e 61 verificações independentes aprovados. Não comprova transferência contínua de dados; a continuidade com o painel minimizado foi validada no ensaio separado acima.
- Motor de seleção de saída implementado; o [teste real do OneDrive](docs/teste-onedrive-wifi.md#conclusão-e-parada-normal) teve download em progresso, conclusão confirmada pelo cliente/usuário e 31 conexões TCP/IPv4 distintas observadas na Wi-Fi. A parada pelo painel encerrou o serviço e restaurou as opções temporárias, sem mudar rotas, métricas ou regras salvas. A coleta foi por amostras; UDP/QUIC e IPv6 continuam pendentes. Consulte [ativação, prova isolada e reversão](docs/roteamento-nativo.md). Requer API disponível, Administrador e `routepolicies` habilitado no Windows.

O status “conectada” da interface e o status “salvo” da regra não confirmam roteamento. Na sessão iniciada pelo painel, a UI recebe o resultado por named pipe autenticado; o heartbeat em arquivo continua informativo, com revisão e expiração. “Política aceita” confirma o registro pelo Windows, não tráfego medido. Steam inclui seu auxiliar conhecido quando a opção estiver marcada; jogos precisam de regras próprias.

## Executar no Windows

Requer .NET SDK 8. Compile toda a solução para disponibilizar também o executável do serviço:

```powershell
dotnet build "E:\Codes\hobby\netlane\NetLane.sln" -c Release
```

Abra a interface sem elevação:

```powershell
& "E:\Codes\hobby\netlane\src\NetLane.UI\bin\Release\net8.0-windows\NetLane.UI.exe"
```

Em **Diagnóstico → Controle do serviço**, use **Iniciar serviço** e aprove o UAC. Se necessário, marque antes a autorização explícita de `routepolicies` temporário. Ela começa desmarcada; sem autorização e com as opções desativadas, o início é recusado. **Parar** aguarda a limpeza; **Reiniciar** só prossegue após confirmá-la. Fechar a janela encerra a sessão que ela iniciou. Consulte os [limites e a recuperação](docs/controle-servico.md).

Alternativamente, o serviço pode rodar em outro PowerShell, como administrador. Nesse modo externo ele **não habilita** opções globais e não é controlado pelos botões do painel; consulte os [pré-requisitos do Windows](docs/roteamento-nativo.md#pré-requisito-global-do-windows):

```powershell
dotnet run --project "E:\Codes\hobby\netlane\src\NetLane.Service"
```

Reinicie o serviço após atualizar o código. Alterações de regras salvas pela UI são lidas no próximo ciclo do serviço, de 10 segundos por padrão.

O alvo local de teste agora é **OneDrive → Wi-Fi**, com a regra do Steam desabilitada. Para [validar a sincronização](docs/teste-onedrive-wifi.md), mantenha a sessão do painel ativa até concluir o ensaio. O controlador de teste `-UntilStopped` continua como alternativa com coleta de evidências. **Não execute os dois controladores ao mesmo tempo.**

No checkout, a UI usa `src/NetLane.Service/netlane-rules.json`, inclusive quando aberta de outra pasta. O caminho aparece em **Diagnóstico → Configuração local**, onde também é possível copiar um resumo do estado do serviço. O [pacote do instalador](docs/instalador-local.md) usa `%LOCALAPPDATA%\NetLane\netlane-rules.json`, sem importar as regras do checkout. Uma publicação portátil sem o marcador de instalação mantém o comportamento anterior: procura o arquivo junto ao executável quando não encontra checkout. A instalação e a migração real dos dados ainda não foram executadas.

Em **Visão geral**, abra **Gerenciar interfaces** e marque as placas desejadas, como Ethernet e Wi-Fi. A preferência é salva automaticamente em `%LOCALAPPDATA%\NetLane\interface-selection.json`; o botão de salvar permite repetir uma gravação que tenha falhado. A seleção controla o painel e as opções oferecidas nas regras do NetLane, sem ligar/desligar placas no Windows e sem remover regras existentes. A seleção inicial prioriza interfaces conectadas com gateway; adaptadores virtuais podem ser selecionados manualmente.

Clique no cartão de uma conexão para ver sua medição. As leituras são atualizadas a cada 2 segundos. **Reiniciar medição** zera somente os totais e o gráfico daquela interface. Os volumes começam quando a UI abre e não são um histórico diário/mensal; incluem tráfego local e Internet de todos os aplicativos. Intervalos com falha de leitura são desconsiderados. As preferências permanecem ao reabrir a UI, mas os totais da medição não são persistidos.

Em **Conexões**, pesquise por aplicativo, PID ou interface e compare **Regra configurada** com **Saída observada · IP local**. Cada PID tem sua própria linha; auxiliares são executáveis separados. A lista inclui interfaces fora da seleção do painel, pode indicar mais de uma saída e retira dados vencidos ou com falha. Não mede bytes por app, não inclui UDP/QUIC ou IPv6 e não prova que a política causou a saída observada. Conexões antigas podem permanecer na mesma interface após parar o serviço.

- “Adicionar aplicativo” seleciona um arquivo `.exe`; a regra começa em Automático.
- Escolher uma placa grava o modo e o GUID correspondente. Uma escolha explícita indisponível não é trocada silenciosamente por outra placa.
- “Automático”, desabilitar ou remover a regra libera o aplicativo no próximo ciclo do serviço.
- “Salvar alterações” grava todas as regras, inclusive as ocultas pela pesquisa.
- A versão anterior fica em `netlane-rules.json.bak`. JSON inválido e conflito com alteração externa são informados sem substituir o arquivo por exemplos.

## Verificar

```powershell
dotnet build "E:\Codes\hobby\netlane\NetLane.sln" --configuration Release
dotnet test "E:\Codes\hobby\netlane\NetLane.sln" --configuration Release --no-build
```

Os testes automatizados usam arquivos temporários e sessões WFP simuladas, incluindo rollback/ABI/heartbeat. O processo auxiliar `NetLane.ControlProbe` exercita o canal de controle sem motor WFP, `netsh` ou elevação. `WindowsCounters` lê os contadores reais; `WindowsConnections` consulta conexões e identidades de processos em modo somente leitura. Nenhum teste de `dotnet test` instala políticas ou altera a conectividade. A prova opt-in `--verify-routing` aplica políticas temporárias somente ao próprio executável da PoC e exige elevação; não se confunde com a antiga consulta `--check-public-ip`, que usa bind manual no curl.

## Planejamento

- [Visão do produto](docs/Planejamento%20do%20Projeto%20NetLane.md)
- [Fase 0 — evidências e limites da PoC](docs/plano-de-execucao-fase0.md)
- [Fase 1 — monitor](docs/plano-de-execucao-fase1.md)
- [Fase 2 — políticas no serviço](docs/plano-de-execucao-fase2.md)
- [Fase 3 — interface e próximas entregas](docs/plano-de-execucao-fase3.md)
- [Evolução do motor WFP](docs/wfp-engine-roadmap.md)
- [Roteamento nativo — ativar, verificar e reverter](docs/roteamento-nativo.md)
