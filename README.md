**Português** | [English](README.en.md)

<p align="center"><img src="docs/banner.svg" alt="Suíte Cobalt"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-servidor_de_jogo-CE422B" alt="Rust">
  <img src="https://img.shields.io/badge/Carbon-plugins-5AD51B" alt="Carbon">
  <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/c%C3%B3digo-privado-555" alt="Código privado">
</p>

# Suíte Cobalt

Plugins em C# para servidores de **Rust** com **Carbon**. Cada um funciona sozinho e, juntos, se completam: a loja usa o dinheiro da Economia, as telas viram abas do Menu, os avisos vão para o HUD. Todos têm **editor completo dentro do jogo** e textos em **português e inglês**.

> Esta página é a vitrine da suíte. O código dos plugins é privado por enquanto.

## Plugins

| Plugin | O que faz | Versão |
|---|---|---|
| **Cobalt Kits** | Kits com espera, limite de usos, níveis e acesso VIP | 0.45.7 |
| **Cobalt Menu** | Menu do servidor: regras, comandos, VIP, wipe, links e as telas dos outros plugins numa janela só | 0.15.6 |
| **Cobalt HUD** | Informações fixas na tela do jogador: eventos, relógio, saldo e avisos | 1.8.2 |
| **Cobalt Loja** | Loja do servidor com compra, venda e mercado entre jogadores | 0.4.3 |
| **Cobalt Economia** | Dinheiro do servidor: contas, transferências e extrato | 0.6.2 |
| **Cobalt Skills** | Árvores de habilidades com XP, níveis, missões e bônus | 0.2.18 |
| **Cobalt Mochila** | Mochila aberta como caixa do próprio jogo | 0.4.2 |
| **Cobalt Skins** | Troca de skins, conjuntos, central de travas, pedidos e construção | 0.3.0 |
| **Cobalt Stacks** | Tamanho de pilha por item, categoria, grupo e lugar | 0.2.4 |
| **Cobalt Statistics** | Estatísticas por jogador e ranking | 1.2.2 |
| **Cobalt Image Library** | Biblioteca de imagens por URL, com cache que sobrevive ao reinício | 0.3.2 |
| **Cobalt Teleporte** | Casas, amigos e pontos do servidor | 0.1.1 |
| **Cobalt PVE** | Regras de dano e saque, zonas e agenda de PVP | 0.1.0 |
| **Cobalt NPC** | Inimigos com modelos, postos, patrulha e chefes | 0.1.1 |
| **Cobalt Construção** | Melhorar, remover e portas que fecham sozinhas | 0.1.1 |
| **Cobalt Veículos** | Garagem: comprar, chamar, guardar e trancar | 0.1.1 |
| **Cobalt Fornalha** | Forno mais rápido, divisão automática e reciclador de bolso | 0.1.0 |
| **Cobalt Clãs** | Clãs, cargos, alianças e acesso compartilhado | 0.1.1 |
| **Cobalt Admin** | Jogadores, denúncias, punições e papéis | 0.1.0 |
| **Cobalt Chat** | Títulos, filtro, avisos e mensagens privadas | 0.1.2 |
| **Cobalt Passe** | Passe de temporada, missões e prêmio diário | 0.1.0 |
| **Cobalt Eventos** | Satélite de carga, chefe e comboio blindado no mapa | 0.1.0 |
| **Cobalt Bases** | Bases inimigas para invadir, com gerador próprio, importador do CopyPaste, chefe e ondas | 0.1.0 |

**Estado:** cada versão passa no autoteste num servidor de Rust com Carbon. O teste com jogadores ainda não foi feito.

## Como a suíte é feita

- **Interface igual em todos:** mesma base visual, grade, cores e botões.
- **Telas conferidas** em 1366x768, 1920x1080 e 2560x1440 antes de cada versão.
- **Todo comando em dois idiomas:** nome em português e em inglês.
- **Desempenho:** relógios só enquanto a tela está aberta, trabalho mínimo nos ganchos do jogo e gravação em disco em lote.
- **Sem dependência obrigatória:** plugins de terceiros são opcionais.
- **Manual completo** de cada plugin, em português e inglês.

## Em imagens

Telas desenhadas a partir do que cada plugin envia ao jogo, com dados de exemplo.

<p align="center"><img src="docs/screenshots/kits.png" width="840" alt="Kits: lista, itens e nível do kit"><br><sub>Kits: lista, itens e nível do kit</sub></p>
<p align="center"><img src="docs/screenshots/skills.png" width="840" alt="Skills: árvore de habilidades"><br><sub>Skills: árvore de habilidades</sub></p>
<p align="center"><img src="docs/screenshots/veiculos.png" width="840" alt="Veículos: garagem do jogador"><br><sub>Veículos: garagem do jogador</sub></p>
<p align="center"><img src="docs/screenshots/clas.png" width="840" alt="Clãs: membros e cargos"><br><sub>Clãs: membros e cargos</sub></p>
<p align="center"><img src="docs/screenshots/pve.png" width="840" alt="PVE: zonas do servidor"><br><sub>PVE: zonas do servidor</sub></p>
<p align="center"><img src="docs/screenshots/teleporte.png" width="840" alt="Teleporte: casas salvas"><br><sub>Teleporte: casas salvas</sub></p>
<p align="center"><img src="docs/screenshots/bases.png" width="840" alt="Bases: lista de bases inimigas no mapa"><br><sub>Bases: lista de bases inimigas no mapa</sub></p>

## Roteiro

1. Teste no jogo com a suíte completa.

## Autor

[Kelvin Mandriaza](https://github.com/mandriaza) · Efeito Code
