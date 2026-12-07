# Ligar o Rocket League ao FreeDeck

Faz-se **uma vez** e demora 1 minuto. Depois, quando estiveres a jogar, o telemóvel mostra sozinho:
o resultado e o tempo, o último golo (quem marcou, assistência, velocidade), as tuas stats, as das
duas equipas e o resumo de hoje (vitórias/derrotas, série, golos, defesas…).

É seguro: o FreeDeck usa a **Stats API oficial** do Rocket League (feita pela Psyonix para isto).
Só lê dados — não carrega em teclas nem mexe no jogo, por isso não há problema com o anti-cheat.

## Passos

1. No PC, clica no ícone do **FreeDeck** junto ao relógio → **Configurar Rocket League…**
2. **O jogo:** o FreeDeck procura o Rocket League sozinho (Epic Games ou Steam).
   Se aparecer "Não encontrei", carrega em **Escolher pasta…** e escolhe a pasta `rocketleague`
   (normalmente em `C:\Program Files\Epic Games\rocketleague`).
3. **Ligar os dados do jogo:** carrega em **Ativar**.
   - Se o jogo estiver numa pasta protegida, o Windows pede permissão de administrador **uma vez** → **Sim**.
4. **(Opcional) O teu nome no jogo:** escreve-o e carrega em **Guardar nome**.
   Se não escreveres, o FreeDeck descobre qual é o teu carro no início de cada jogo.
5. Se o Rocket League estava aberto, **fecha-o e abre-o outra vez** (o jogo só lê isto ao arrancar).
6. Joga! No telemóvel aparece o separador **Rocket League** e, quando começa um jogo, o FreeDeck salta para lá.

## O que conta para "Hoje"
Só os jogos **online** que chegam ao fim. Jogos contra bots e treino livre não contam.
Fica guardado no teu PC (pasta do FreeDeck → `dados\rl_stats.json`).

## Se algo correr mal

| O que aparece | O que fazer |
|---|---|
| "Não encontrei o Rocket League" | Escolher pasta… → a pasta `rocketleague` (a que tem `TAGame` e `Binaries`). |
| "Reinicia o Rocket League" | Fecha o jogo e abre outra vez. |
| O jogo está aberto mas fica "à espera dos dados" | Confirma que o passo 3 está "Ativado ✓" e reinicia o jogo. |
| As "minhas stats" não aparecem | Escreve o teu nome no jogo no passo 4 (tal e qual aparece no jogo). |

## O que o FreeDeck muda no PC
Só uma linha num ficheiro de configuração do jogo (`TAGame\Config\DefaultStatsAPI.ini`, e o
`TAStatsAPI.ini` em Documentos, se existir): `PacketSendRate=10`. Antes de mexer guarda uma cópia
(`.antes-freedeck`).

**Para desfazer:** Configurar Rocket League… → **Desligar os dados do jogo**. Ao **desinstalar** o
FreeDeck isto também é desfeito (se o jogo estiver numa pasta protegida, o desinstalador pode não
conseguir — usa antes o botão Desligar).
