<div align="center">

<img src="imagens/logo.png" alt="" width="96">

# FreeDeck

**O teu telemóvel ou iPad como painel de controlo do PC.**
Som, Discord, Rocket League e Assetto Corsa ao vivo, e temperaturas, num ecrã ao lado do teclado.

[![Descarregar para Windows](https://img.shields.io/badge/Descarregar-Windows%2010%20%2F%2011-d92d20?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/RubenLaranjo/FreeDeck/releases/latest/download/FreeDeck-win-Setup.exe)
&nbsp;
[![Última versão](https://img.shields.io/github/v/release/RubenLaranjo/FreeDeck?style=for-the-badge&label=vers%C3%A3o&color=1f1f22)](https://github.com/RubenLaranjo/FreeDeck/releases/latest)

<img src="imagens/ipad-inicio.png" alt="FreeDeck no iPad: áudio, Discord e Rocket League no ecrã inicial" width="820">

</div>

---

## O que faz

| | |
|---|---|
| 🔊 **Som** | Volume geral e de cada app (Spotify, Discord, jogo, browser…), silenciar com um toque. |
| 🎧 **Discord** | Quem está na sala e quem está a falar, volume de cada pessoa, micro e som, entrar e sair de salas. |
| 🚗 **Rocket League** | Marcador e tempo ao vivo, as duas equipas, os últimos golos com a velocidade, e as tuas estatísticas do dia. A página muda sozinha para o jogo quando começa. |
| 🏎️ **Assetto Corsa** | Painel de corrida para o Assetto Corsa Competizione (e o Assetto Corsa original): mudança, rotações, velocidade, delta, tempos, pneus e travões, TC/ABS/BB/MAP, combustível, bandeiras e chuva. Abre sozinho quando entras em pista; não é preciso configurar nada. |
| 🌡️ **PC** | Uso e temperatura do CPU e da GPU, sempre no canto de cima. |

- **Nada para instalar no telemóvel:** abre no browser e fica no ecrã principal como uma app.
- **Funciona em qualquer ecrã:** iPad deitado ou em pé, telemóvel em pé ou deitado.
- **Atualiza-se sozinho:** quando sai uma versão nova, o FreeDeck instala-a sem fazeres nada.

<div align="center">
<img src="imagens/tel-discord.png" alt="Discord no telemóvel" width="250">
&nbsp;&nbsp;
<img src="imagens/tel-som.png" alt="Som no telemóvel" width="250">
</div>

<div align="center">
<img src="imagens/ipad-rl.png" alt="Rocket League ao vivo no iPad" width="820">
</div>

<div align="center">
<img src="imagens/ipad-ac.png" alt="Painel do Assetto Corsa no iPad" width="820">
&nbsp;&nbsp;
<img src="imagens/tel-ac.png" alt="Painel do Assetto Corsa no telemóvel" width="250">
</div>

---

## Instalar (5 minutos)

> Precisas de um PC com **Windows 10 ou 11** e de o telemóvel ligado **à mesma rede Wi‑Fi** que o PC.

**1. Descarrega e abre o instalador**

[**⬇ FreeDeck-win-Setup.exe**](https://github.com/RubenLaranjo/FreeDeck/releases/latest/download/FreeDeck-win-Setup.exe) — não pede palavra-passe de administrador.

**2. Se aparecer «O Windows protegeu o PC»**

É normal: o FreeDeck é feito por uma pessoa e não por uma empresa com certificado pago.
Carrega em **Mais informações** e depois em **Executar mesmo assim**.

**3. Permite o acesso na Firewall**

Quando o Windows perguntar, carrega em **Permitir acesso**.
⚠️ Se carregares em *Cancelar*, o telemóvel não consegue ligar (vê [Problemas](#problemas)).

**4. Lê o QR code com o telemóvel**

O FreeDeck abre sozinho com um QR code. Aponta a câmara do telemóvel e abre o link.
O QR volta a aparecer quando quiseres: ícone do FreeDeck junto ao relógio → **Mostrar QR code**.

**5. Põe no ecrã principal**

- **iPhone / iPad:** no Safari, **Partilhar** → **Adicionar ao ecrã principal**.
- **Android:** no Chrome, menu **⋮** → **Adicionar ao ecrã principal** (a página também te mostra uma faixa a explicar).

Pronto. Abre sempre pelo ícone e já entra ligado ao teu PC.

---

## Ligar o resto (opcional)

Tudo no menu do ícone do FreeDeck, junto ao relógio:

| Opção | O que precisas |
|---|---|
| **Jogos ▸** | Um visto por jogo. Tira o visto ao jogo que não queres ver no telemóvel. |
| **Configurar Discord…** | Criar uma «aplicação» tua no site do Discord (5 min). Passo a passo: [guia do Discord](guias/guia-discord.md). |
| **Configurar Rocket League…** | Um clique em **Ativar** e reiniciar o jogo. Passo a passo: [guia do Rocket League](guias/guia-rocket-league.md). |
| **Temperatura do CPU…** | O Windows não dá a temperatura do CPU sem um driver. O FreeDeck instala o PawnIO (gratuito, assinado) e pede autorização uma vez. A temperatura da GPU funciona sem nada. |

---

## Atualizações

Não tens de fazer nada. O FreeDeck procura versões novas aqui de 30 em 30 minutos, instala-as e reinicia sozinho. O telemóvel continua ligado.
O que mudou em cada versão está em [Releases](https://github.com/RubenLaranjo/FreeDeck/releases).

## Desinstalar

**Definições → Aplicações → FreeDeck → Desinstalar** (ou o atalho *Desinstalar FreeDeck* na pasta da app).
Desfaz tudo o que o FreeDeck mudou: configuração, ligação ao Discord, a linha que ativou no Rocket League e a temperatura do CPU (o Windows pede autorização uma vez).

## É seguro?

- A página só existe **dentro da tua rede**. Nada passa pela internet nem por servidores de ninguém.
- Só controla o PC quem tiver o **código secreto do teu QR code**. Para cortar o acesso a todos os telemóveis: menu → **Recomeçar…** (gera um código novo).
- No Assetto Corsa só **lê** a memória partilhada que o jogo oferece (a mesma que usam os overlays); não mexe no jogo nem nos ficheiros.
- No Rocket League só **lê** as estatísticas pela Stats API oficial da Psyonix; não mexe no jogo.

## Problemas

| O que acontece | O que fazer |
|---|---|
| O telemóvel não abre a página | Confirma que o telemóvel está na **mesma Wi‑Fi** que o PC (não nos dados móveis). |
| Continua sem abrir | Provavelmente carregaste em *Cancelar* na Firewall. **Painel de Controlo → Firewall do Windows Defender → Permitir uma aplicação** → marca o **FreeDeck** em *Privada* e *Pública*. |
| Diz «sem acesso» | O código mudou (alguém usou *Recomeçar*). Lê o QR code outra vez. |
| Deixou de ligar de um dia para o outro | O router deu outro endereço ao PC. Lê o QR code outra vez e volta a pôr no ecrã principal. |
| Outra coisa qualquer | Menu do FreeDeck → **Abrir pasta local** → envia o ficheiro `log.txt` a quem te deu o FreeDeck. |

---

<div align="center">
<sub>Feito por <a href="https://github.com/RubenLaranjo">Ruben Laranjo</a> · Windows 10/11 · Este repositório tem só os instaladores.</sub>
</div>
