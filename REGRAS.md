<p align="center"><b>Português (BR)</b> · <a href="RULES.md">English</a></p>

# 📜 Regras Oficiais — CLI Dungeon

O **CLI Dungeon** é um desafio focado em engenharia de software assistida por IA sob restrição: construir um RPG simples no terminal usando **exclusivamente o modelo de IA mais barato/leve disponível, com effort no mínimo**.

---

## 1. Regra da Inteligência Artificial

### Regra Geral
Você deve usar **o modelo mais leve/rápido disponível na plataforma que você usa, sem modo de raciocínio avançado**, configurado com o **effort (esforço de raciocínio) no mínimo** permitido pela ferramenta.

O objetivo dessa regra é intencional: modelos topo de linha resolvem um escopo pequeno com um único prompt. Com um modelo leve e rápido, você precisa **arquitetar bem o código, dividir o trabalho em tarefas menores e revisar o que está sendo gerado**.

### Critério para Planos Pagos, Gratuitos e Modelos Locais
Como nem todo mundo usa a mesma plataforma ou plano pago, use a equivalência abaixo:

- **Planos pagos / APIs comerciais:** escolha o modelo de entrada (tier mais barato) da família, com *reasoning effort* desativado ou no mínimo (ex.: modelos **mini**, **flash**, **flash-lite**, **haiku**, **nano** ou equivalentes).
- **Planos gratuitos:** use o modelo padrão mais leve e rápido oferecido no plano gratuito da sua ferramenta, **sem ativar modos "Thinking", "Deep Research", "Pro" ou raciocínio estendido**.
- **Modelos locais (Ollama, llama.cpp, LM Studio, etc.):** utilize modelos pequenos/leves (ex.: faixa de até ~7B–9B parâmetros sem modo *thinking* ativado).

### O que NÃO é permitido
- Trocar temporariamente para um modelo topo de linha ou modo de raciocínio avançado para "arquitetar o projeto" ou "destravar um bug".
- Usar agentes autônomos rodando modelos frontier por baixo dos panos.
- Gerar o jogo inteiro com um modelo forte e apenas polir o README com o modelo leve.

> **Código manual:** você pode (e deve!) revisar, editar e escrever código manualmente para guiar o projeto, corrigir detalhes ou manter a arquitetura limpa — o que é restrito é o **nível da IA** utilizada.

---

## 2. Escopo Mínimo Obrigatório (4 Pilares)

Para manter o desafio enxuto e com um ciclo de jogo completo, seu RPG deve rodar no terminal e implementar no mínimo:

1. **Início**
   - Fluxo claro de entrada no jogo (ex.: menu inicial, título, introdução ou criação/escolha básica de personagem) e transição para a partida.
2. **Batalha**
   - Combate jogável no terminal (por turnos ou em tempo real) contra inimigos, com escolhas reais para o jogador (ex.: atacar, defender, usar item, habilidade, fugir) e recompensas ao vencer (ex.: ouro, XP, itens).
3. **Loja**
   - Local ou menu onde o jogador gasta recursos obtidos durante a partida para comprar itens, poções, equipamentos ou melhorias que impactam as batalhas.
4. **Fim (Vitória e Derrota)**
   - **Derrota (*Game Over*):** quando o personagem perde todos os pontos de vida ou falha no objetivo, com mensagem clara de fim de jogo (e opção de reiniciar ou sair).
   - **Vitória (obrigatório):** além do *Game Over*, o jogo **precisa ter uma condição de vitória clara e alcançável** (ex.: derrotar um chefe final, completar X andares/batalhas, acumular determinado artefato/objetivo) para fechar o ciclo completo do jogo.

---

## 3. Tecnologia, Linguagem e Prazo

- **Data de fim (Prazo):** **indeterminada no momento** — as submissões seguem abertas até que uma data de encerramento seja definida.
- **Linguagem:** livre (Python, Go, Rust, TypeScript/Node.js, C, C++, Ruby, Bash, etc.).
- **Interface de Terminal (TUI/CLI):** livre! Pode ser texto puro (`stdin`/`stdout`) ou usar bibliotecas visuais como *Textual*, *Rich*, *Bubbletea*, *Ratatui*, *Ink*, *ncurses*, entre outras.
- **Originalidade e extras:** sistemas extras (mapa, inventário avançado, áudio ASCII, animações, save/load, múltiplos inimigos) são bem-vindos, desde que os 4 pilares obrigatórios funcionem bem no conjunto final.

---

## 4. Critérios de Entrega (Submission)

Como cada participante pode escolher uma linguagem diferente, a entrega foi pensada para que qualquer pessoa consiga avaliar e apreciar seu jogo sem precisar instalar 10 compiladores diferentes.

No repositório do seu jogo, inclua obrigatoriamente:

1. **Código-fonte completo** do RPG de terminal.
2. **`README.md` simples e objetivo** explicando:
   - como instalar dependências (se houver) e **como rodar o jogo** no terminal;
   - qual **modelo de IA, plataforma e nível de effort** você usou durante o desenvolvimento.
3. **Vídeo curto ou GIF de até 30 segundos** mostrando o jogo funcionando na prática (passando pelo fluxo principal: início, batalha, loja e fim/vitória).

### Como enviar neste repositório
1. Faça um **fork** deste repositório.
2. Adicione uma nova linha na tabela de **[SUBMISSIONS.md](SUBMISSIONS.md)** com os dados do seu jogo e o link para o vídeo/GIF.
3. Abra um **Pull Request** usando o [template de submissão](.github/pull_request_template.md).
