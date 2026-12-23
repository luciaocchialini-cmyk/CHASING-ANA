# A caminho da escola

Jogo de aventura e quiz em português. Uma menina atravessa 16 fases até a escola, com chuva, neve, vulcão, floresta, mar e animais que tentam roubar seus livros, sucos e lancheira. No caminho, uma coruja professora faz perguntas de matemática, geografia e inglês.

![Ícone do jogo](icons/icone-192.png)

## Colocar no ar

1. No repositório, abra **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Em **Branch**, escolha `main` e a pasta `/ (root)`, e clique em **Save**.

Em alguns minutos o GitHub mostra ali o endereço do jogo. No plano gratuito do GitHub, o repositório precisa ser público.

## Instalar como app

Abra o endereço do jogo no aparelho:

- **Android (Chrome):** menu ⋮ → **Instalar app** ou **Adicionar à tela inicial**.
- **iPhone e iPad (Safari):** botão Compartilhar → **Adicionar à Tela de Início**.
- **Computador (Chrome ou Edge):** ícone de instalar na barra de endereço.

Depois de aberto uma vez com internet, o jogo funciona sem conexão.

## Controles

| Ação | Celular | Teclado |
| --- | --- | --- |
| Pular (de novo no ar: pulo duplo) | botão Pular ou toque na cena | espaço, W ou seta para cima |
| Guarda-chuva (segurar) | botão Guarda-chuva | S ou seta para baixo |
| Pausar | botão de pausa | P ou Esc |
| Responder ao quiz | toque na resposta | 1, 2 ou 3 |

## Mudar o jogo

Tudo está em `index.html`, sem instalação nem compilação:

- `LV`: as fases, com cores, obstáculos e dicas.
- `MODES`: velocidade e dificuldade por idade.
- `GEO` e `ING`: perguntas, no formato `pergunta|certa|errada|errada`, em três listas (Passeio, Aventura, Desafio).
- `sum()`: as contas de matemática, sorteadas na hora.

Para testar no computador: `python3 -m http.server` e abra `http://localhost:8000`.

## Privacidade

O jogo não coleta dados, não tem anúncios e não pede cadastro. O progresso fica salvo só no aparelho.

## Fontes

Grandstander e Nunito, sob a SIL Open Font License (textos em `fonts/`).
