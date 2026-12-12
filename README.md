<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/header/graph.svg?title=CLI+Dungeon&subtitle=RPG+de+terminal+em+1+semana+usando+a+IA+mais+leve&align=left&mode=dark" />
    <img alt="CLI Dungeon" src="https://shieldcn.dev/header/graph.svg?title=CLI+Dungeon&subtitle=RPG+de+terminal+em+1+semana+usando+a+IA+mais+leve&align=left&mode=light" />
  </picture>
</p>

<p align="center"><b>Português (BR)</b> · <a href="README.en.md">English</a></p>

<p align="center">
  <img alt="Duração: 1 Semana" src="https://shieldcn.dev/badge/Dura%C3%A7%C3%A3o-1_Semana-0EA5E9.svg?variant=branded&size=sm" />
  <img alt="Escopo: Início, Batalha, Loja, Fim" src="https://shieldcn.dev/badge/Escopo-Batalha_%E2%80%A2_Loja_%E2%80%A2_In%C3%ADcio_%E2%80%A2_Fim-10B981.svg?variant=branded&size=sm" />
  <img alt="IA: Modelo Mais Barato / Effort Mínimo" src="https://shieldcn.dev/badge/IA-Modelo_Mais_Leve_(Effort_M%C3%ADnimo)-F59E0B.svg?variant=branded&size=sm" />
</p>

# 📖 Sobre

O **CLI Dungeon** é um desafio prático de **1 semana** para criar um **RPG simples que roda no terminal**, com uma restrição central que muda completamente o jogo: **você só pode usar o modelo de IA mais barato/leve disponível, com effort no mínimo** (sem modo de raciocínio avançado).

Pedir para um modelo topo de linha gerar um RPG inteiro em um único prompt não tem graça. Já domar um modelo rápido e limitado obriga você a pensar como pessoa desenvolvedora: **arquitetar bem o projeto, quebrar tarefas em partes pequenas e revisar o código de verdade**.

# 📋 Resumo das Regras

> Leia o guia completo e sem brechas em **[REGRAS.md](REGRAS.md)**.

1. **IA restrita ao mínimo:** use apenas o modelo mais barato/leve da sua plataforma, com **effort no mínimo** e **sem raciocínio avançado**. No plano gratuito ou local, vale o modelo mais leve/rápido disponível (ex.: *mini*, *flash*, *haiku* ou modelos locais pequenos).
2. **Escopo mínimo fechado (4 pilares):**
   - **Início:** entrada clara do jogo / novo jogo.
   - **Batalha:** sistema de combate jogável no terminal.
   - **Loja:** compra de itens, equipamentos ou melhorias.
   - **Fim (Vitória e Derrota):** além do clássico *Game Over*, precisa existir uma **condição clara de vitória** (ex.: derrotar um chefe ou concluir o objetivo final).
3. **Liberdade total de stack:** qualquer linguagem e qualquer biblioteca de terminal (*Textual*, *Rich*, *Bubbletea*, *Ratatui*, *ncurses* ou `stdin`/`stdout` puro).
4. **Entrega padronizada:** seu repositório precisa ter um **README simples de como rodar** + um **vídeo curto ou GIF de até 30 segundos** mostrando o jogo funcionando.

# 💻 Como participar e enviar seu jogo

1. Crie um repositório próprio para o seu RPG e desenvolva o jogo dentro do prazo de **1 semana** seguindo as regras em [REGRAS.md](REGRAS.md).
2. Garanta que o seu repositório tenha:
   - instruções claras de instalação e execução no `README.md`;
   - registro de qual modelo de IA (e nível de effort) você utilizou;
   - um **vídeo ou GIF de até 30 segundos** demonstrando o jogo rodando.
3. Faça um **fork** deste repositório, adicione seu projeto na tabela em **[SUBMISSIONS.md](SUBMISSIONS.md)** e abra um **Pull Request** preenchendo o [template de submissão](.github/pull_request_template.md).

# 🏆 Jogos Enviados

Confira a lista de jogos entregues pela comunidade em **[SUBMISSIONS.md](SUBMISSIONS.md)**.
