**Português** | [English](README.en.md)

<p align="center"><img src="docs/banner.png" width="100%" alt="Suíte Cobalt"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-servidor_de_jogo-CE422B" alt="Rust">
  <img src="https://img.shields.io/badge/Carbon-plugins-5AD51B" alt="Carbon">
  <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/c%C3%B3digo-privado-555" alt="Código privado">
</p>

# Suíte Cobalt

Conjunto de plugins em C# para servidores de **Rust** com **Carbon**, feito para o servidor PVE Cobalt. Cada plugin tem **editor completo dentro do jogo** (telas e comandos), textos em **português e inglês** e atenção ao desempenho: nada pode derrubar o FPS do servidor.

> Esta página é a vitrine da suíte. O código dos plugins é privado por enquanto.

## Plugins

| Plugin | O que faz | Estágio |
|---|---|---|
| **Cobalt Kits** | Kits com espera, limite de usos, acesso VIP e tela própria no jogo | Em uso (v0.32) |
| **Cobalt Image Library** | Biblioteca de imagens por URL: fila de download, cache que sobrevive ao reinício e API compatível com o ImageLibrary | Em desenvolvimento (v0.1) |
| **Cobalt Menu** | Menu do servidor: regras, comandos, VIP, wipe e links numa janela só | Em desenvolvimento (v0.2) |
| **Cobalt HUD** | Informações fixas na tela do jogador | Planejado |
| **Cobalt Visualizador** | Ferramenta que desenha fora do jogo a tela que o plugin manda ao Rust, para revisar a interface sem ninguém conectado | Ferramenta interna |

## Como a suíte é feita

- **Interface igual em todos:** mesma base visual, grade, cores e botões, revisada contra a Apple HIG antes de cada tela ir para o jogo.
- **Maquete primeiro:** toda tela nasce como maquete HTML, passa por revisão e só depois vira código.
- **Visualizador:** as telas são desenhadas e conferidas fora do jogo, com perfis de teste (jogador, VIP, moderador, admin).
- **Todo comando em dois idiomas:** nome em português e em inglês.
- **Desempenho:** relógios só enquanto a tela está aberta, ganchos de jogo com trabalho mínimo e gravação em disco em lote.
- **Cada versão revisada:** README, comandos e capturas atualizados juntos.

## Cobalt Kits em imagens

As telas abaixo são da maquete HTML, com as mesmas medidas da tela do plugin.

<p align="center"><img src="docs/screenshots/lista-kits.png" width="840" alt="Tela de kits com a lista à esquerda e o detalhe do kit à direita"></p>
<p align="center"><img src="docs/screenshots/kit-em-espera.png" width="840" alt="Tela de kits logo depois de pegar um kit, com a contagem regressiva da espera"></p>
<p align="center"><img src="docs/screenshots/categorias.png" width="840" alt="Tela de kits com abas de categoria"></p>

## Roteiro

1. Cobalt Kits: teste final no jogo.
2. Cobalt Image Library e Cobalt Menu: concluir telas e testar.
3. Cobalt HUD: sair do papel.
4. Cobalt Statistics: estatísticas por jogador para a suíte.
5. Editor web para toda a suíte (depois do editor no jogo).

## Autor

[Kelvin Mandriaza](https://github.com/mandriaza) · Efeito Code
