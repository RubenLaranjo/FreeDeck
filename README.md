<div align="center">

<img src="imagens/logo.png" alt="" width="96">

# FreeDeck

**O teu telemóvel ou iPad como painel de controlo do PC.**<br>
Som, Discord e jogos ao vivo, num ecrã ao lado do teclado.

[![Descarregar para Windows](https://img.shields.io/badge/Descarregar-Windows%2010%20%2F%2011-d92d20?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/RubenLaranjo/FreeDeck/releases/latest/download/FreeDeck-win-Setup.exe)
&nbsp;
[![Última versão](https://img.shields.io/github/v/release/RubenLaranjo/FreeDeck?style=for-the-badge&label=vers%C3%A3o&color=1f1f22)](https://github.com/RubenLaranjo/FreeDeck/releases/latest)

<img src="imagens/ipad-inicio.png" alt="FreeDeck no iPad: som, Discord e jogo no ecrã inicial" width="820">

[O que faz](#o-que-faz) · [Jogos](#jogos) · [Instalar](#instalar-5-minutos) · [Menu do FreeDeck](#menu-do-freedeck) · [Problemas](#problemas)

</div>

---

## O que faz

| | |
|---|---|
| 🔊 **Som** | Volume geral e de cada app (Spotify, Discord, jogo, browser…), silenciar com um toque. |
| 🎧 **Discord** | Quem está na sala e quem está a falar, volume de cada pessoa, micro e som, entrar e sair de salas. |
| 🎮 **Jogos** | Dados do jogo ao vivo. A página muda sozinha para o jogo quando começas a jogar. [Ver jogos ↓](#jogos) |
| 🌡️ **PC** | Uso e temperatura do CPU e da GPU, sempre no canto de cima. |

- **Nada para instalar no telemóvel:** abre no browser e fica no ecrã principal como uma app.
- **Funciona em qualquer ecrã:** iPad deitado ou em pé, telemóvel em pé ou deitado.
- **Atualiza-se sozinho:** quando sai uma versão nova, o FreeDeck instala-a sem fazeres nada.

<div align="center">
<img src="imagens/tel-som.png" alt="Som no telemóvel" width="240">
&nbsp;&nbsp;
<img src="imagens/tel-discord.png" alt="Discord no telemóvel" width="240">
</div>

---

## Jogos

| Jogo | O que mostra | O que tens de fazer |
|---|---|---|
| 🚗 **Rocket League** | Marcador e tempo, as duas equipas, os últimos golos com a velocidade e as tuas estatísticas do dia. | Ativar uma vez: [guia do Rocket League](guias/guia-rocket-league.md) (1 minuto). |
| 🏎️ **Assetto Corsa Competizione** | Painel de corrida: mudança, rotações, velocidade, delta, tempos, pneus e travões, TC/ABS/BB/MAP, combustível, bandeiras e chuva. | Nada. Abre sozinho quando entras em pista. |
| 🏎️ **Assetto Corsa** (original) | O mesmo painel, sem delta, chuva, luzes e ajudas (o jogo não os dá). | Nada. |

**Não queres um jogo no telemóvel?** Ícone do FreeDeck junto ao relógio → **Jogos ▸** → tira-lhe o visto.
Os jogos novos chegam com as atualizações.

### Rocket League
<div align="center">
<img src="imagens/ipad-rl.png" alt="Rocket League ao vivo no iPad" width="820">
</div>

### Assetto Corsa
<div align="center">
<img src="imagens/ipad-ac.png" alt="Painel do Assetto Corsa no iPad" width="820">
</div>

---

## Instalar (5 minutos)

> Precisas de um PC com **Windows 10 ou 11** e de o telemóvel ligado **à mesma rede Wi‑Fi** que o PC.

1. **Descarrega e abre o instalador:** [**⬇ FreeDeck-win-Setup.exe**](https://github.com/RubenLaranjo/FreeDeck/releases/latest/download/FreeDeck-win-Setup.exe). Não pede palavra-passe de administrador.
2. **Se aparecer «O Windows protegeu o PC»:** carrega em **Mais informações** → **Executar mesmo assim**.
   É normal: o FreeDeck é feito por uma pessoa e não por uma empresa com certificado pago.
3. **Firewall:** quando o Windows perguntar, carrega em **Permitir acesso**.
   ⚠️ Se carregares em *Cancelar*, o telemóvel não consegue ligar (vê [Problemas](#problemas)).
4. **Lê o QR code com o telemóvel:** o FreeDeck abre sozinho com um QR code. Aponta a câmara e abre o link.
5. **Põe no ecrã principal:**
   - **iPhone / iPad:** no Safari, **Partilhar** → **Adicionar ao ecrã principal**.
   - **Android:** no Chrome, menu **⋮** → **Adicionar ao ecrã principal**.

Pronto. Abre sempre pelo ícone e já entra ligado ao teu PC.

---

## Menu do FreeDeck

Clica no ícone do FreeDeck junto ao relógio:

| Opção | Para quê |
|---|---|
| **Mostrar QR code** | Ligar outro telemóvel ou tablet. |
| **Jogos ▸** | Um visto por jogo: escolhe os que aparecem no telemóvel. |
| **Configurar Discord…** | Ligar o Discord. Precisas de criar uma «aplicação» tua no site do Discord (5 min): [guia do Discord](guias/guia-discord.md). |
| **Configurar Rocket League…** | Um clique em **Ativar** e reiniciar o jogo: [guia do Rocket League](guias/guia-rocket-league.md). |
| **Temperatura do CPU…** | O Windows não dá a temperatura do CPU sem um driver. O FreeDeck instala o PawnIO (gratuito, assinado) e pede autorização uma vez. A da GPU funciona sem nada. |
| **Abrir pasta local** | A pasta com o `log.txt` (para quando algo corre mal). |
| **Recomeçar…** | Gera um código novo: todos os telemóveis perdem o acesso e têm de ler o QR outra vez. |

---

## Perguntas

**Como atualizo?** Não tens de fazer nada. O FreeDeck procura versões novas de 30 em 30 minutos, instala-as e reinicia sozinho; o telemóvel continua ligado. O que mudou está em [Releases](https://github.com/RubenLaranjo/FreeDeck/releases).

**Como desinstalo?** **Definições → Aplicações → FreeDeck → Desinstalar.** Desfaz tudo o que o FreeDeck mudou: configuração, ligação ao Discord, a linha que ativou no Rocket League e a temperatura do CPU (o Windows pede autorização uma vez).

**É seguro?**
- A página só existe **dentro da tua rede**. Nada passa pela internet nem por servidores de ninguém.
- Só controla o PC quem tiver o **código secreto do teu QR code**. Para cortar o acesso a todos: menu → **Recomeçar…**
- Nos jogos o FreeDeck só **lê** dados: no Rocket League pela Stats API oficial da Psyonix, no Assetto Corsa pela memória partilhada do jogo (a mesma que usam os overlays). Não carrega em teclas nem mexe no jogo.

---

## Problemas

| O que acontece | O que fazer |
|---|---|
| O telemóvel não abre a página | Confirma que o telemóvel está na **mesma Wi‑Fi** que o PC (não nos dados móveis). |
| Continua sem abrir | Provavelmente carregaste em *Cancelar* na Firewall. **Painel de Controlo → Firewall do Windows Defender → Permitir uma aplicação** → marca o **FreeDeck** em *Privada* e *Pública*. |
| Diz «sem acesso» | O código mudou (alguém usou *Recomeçar*). Lê o QR code outra vez. |
| Deixou de ligar de um dia para o outro | O router deu outro endereço ao PC. Lê o QR code outra vez e volta a pôr no ecrã principal. |
| Um jogo não aparece | Menu → **Jogos ▸**: confirma que tem visto. Se diz «(não encontrado)», o jogo não está numa pasta conhecida da Steam ou da Epic. |
| Outra coisa qualquer | Menu → **Abrir pasta local** → envia o ficheiro `log.txt` a quem te deu o FreeDeck. |

---

<div align="center">
<sub>Feito por <a href="https://github.com/RubenLaranjo">Ruben Laranjo</a> · Windows 10/11 · Este repositório tem só os instaladores.</sub>
</div>
