<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/logo-light.png">
    <img alt="NetLane" src="assets/brand/logo-light.png" width="260">
  </picture>
</p>

# NetLane

Aplicação Windows para **roteamento de rede por aplicativo** usando a API nativa do Windows Filtering Platform (`FwpmConnectionPolicyAdd0`), sem driver de kernel próprio, em evolução para **diagnóstico de rede assistido por IA** com interface em Rust/GPUI e análise de capturas PCAP/PCAPNG.

## Recursos principais

### Roteamento e monitoramento no Windows (linha .NET 8 / WFP)
- **Seleção de interface por executável:** políticas por AppId/LUID aplicadas pelo serviço Windows com `FwpmConnectionPolicyAdd0` (sem driver próprio), com recuperação após perda de Wi-Fi e suspensão/retomada.
- **Conexão padrão (cabo ou Wi-Fi):** troca controlada de prioridade de rota IPv4 com registro atômico de recuperação antes do UAC e reversão segura.
- **Monitor de interfaces e conexões:** consumo em tempo real (Mbps, gráfico de 60 s, totais da sessão), tabela de conexões TCP/IPv4 por aplicativo/PID e sondagens manuais de qualidade (Ping IPv4 / HTTPS, latência, jitter e perda).
- **Bandeja do Windows e controle de sessão:** iniciar, reiniciar e parar o serviço por named pipe autenticado com UAC, sem instalação permanente obrigatória.

### Prévia Rust/GPUI e diagnóstico de pacotes com IA
- **Inspeção local de PCAP/PCAPNG:** leitura em segundo plano com SHA-256, busca, tabela virtualizada, comparação com captura de referência (volume, TCP RST e novos destinos) e captura longa com Npcap/BPF.
- **Contexto revisável para agentes de IA:** seleção de até 16 pacotes com revisão explícita do texto antes de copiar ou enviar para **Codex** (com Claude e Gemini previstos como alternativas), sem anexar bytes brutos ou caminhos locais sem revisão.
- **Exportação e relatórios locais:** amostras filtradas em PCAP/PCAPNG com recibo de hash e rascunhos locais em Markdown, HTML e JSON baseados em evidências.

## Arquitetura

| Camada / Crate | Responsabilidade |
|---|---|
| `crates/netlane-core` | Domínio compartilhado: regras, perfis, métricas, conexão padrão e contratos. |
| `crates/netlane-windows` | Integração Windows: WFP, named pipe autenticado, qualidade, bandeja, ícones e Npcap. |
| `crates/netlane-agent` | Agente de sessão e supervisão de políticas/recuperação. |
| `crates/netlane-capture` | Leitura, indexação, amostragem, referência e exportação de PCAP/PCAPNG. |
| `crates/netlane-ai` | Montagem de contexto revisável, ponte isolada do Codex e relatórios locais. |
| `crates/netlane-app` | Interface desktop nativa em Rust/GPUI com 13 temas claros/escuros. |
| `src/` (`.NET 8`) | Implementação de referência WPF (`NetLane.UI`) + serviço WFP (`NetLane.Service`) + instalador. |

## Como compilar e verificar

### Pré-requisitos
- Windows 10/11 x64
- [.NET SDK 8](https://dotnet.microsoft.com/download/dotnet/8.0) (linha WPF/serviço WFP)
- Rust `1.98` (definido em `rust-toolchain.toml`, MSVC) para a linha Rust/GPUI

### Linha .NET 8 (referência WFP)

```powershell
dotnet build NetLane.sln --configuration Release
dotnet test NetLane.sln --configuration Release --no-build
```

Para abrir a interface sem elevação após compilar:

```powershell
.\src\NetLane.UI\bin\Release\net8.0-windows\NetLane.UI.exe
```

Em **Diagnóstico → Controle do serviço**, use **Iniciar serviço** e aprove o UAC (marcando a autorização explícita de `routepolicies` temporário quando necessário).

### Linha Rust/GPUI (prévia)

```powershell
cargo test                                # crates principais (core, windows, agent, capture, ai)
cargo build -p netlane-app                # interface GPUI (primeira compilação é mais longa)
cargo deny --all-features check advisories
```

Para abrir a prévia Rust com dados fictícios (sem alterar rede nem carregar capturas reais):

```powershell
cargo run -p netlane-app -- --demo
```

## Segurança e limitações

- **Sem driver próprio:** o roteamento usa exclusivamente a API nativa `FwpmConnectionPolicyAdd0` do Windows Filtering Platform; exige privilégio de administrador e `routepolicies` habilitado na sessão ativa.
- **Canal autenticado:** a comunicação entre UI e serviço ocorre por named pipe autenticado; os testes automatizados usam sessões WFP simuladas e nunca alteram a conectividade da máquina.
- **Status da prévia Rust/IA:** captura longa com Npcap real, inferência em conta real do Codex e cobertura completa de UDP/QUIC e IPv6 em produção ainda estão em validação (veja os gates em `docs/`).

## Documentação

- [Visão do produto](docs/Planejamento%20do%20Projeto%20NetLane.md)
- [Diagnóstico de rede com IA](docs/diagnostico-rede-ia.md)
- [Migração para Rust/GPUI](docs/migracao-rust.md)
- [Roteamento nativo WFP — ativar, verificar e reverter](docs/roteamento-nativo.md)
- [Empacotamento e instalador Rust](docs/instalador-rust.md)
- [Histórico de marcos e ensaios](docs/historico-marcos.md)

## Licença

[MIT](LICENSE)
