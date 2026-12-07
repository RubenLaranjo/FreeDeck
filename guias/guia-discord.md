# Ligar o teu Discord ao FreeDeck

Faz-se **uma vez** e demora uns 5 minutos. Vais criar uma "aplicação" tua no Discord (é grátis e só tu a usas).
O FreeDeck precisa dela para conseguir mexer no teu Discord (sala, volumes, micro).
As chaves ficam só no teu PC.

**Precisas de:** o FreeDeck instalado e o Discord **aberto neste PC** (a app, não o browser).

## Passos

1. No PC, clica no ícone do **FreeDeck** junto ao relógio → **Configurar Discord…**
   Abre uma janela com estes mesmos passos e duas caixas para colar.
2. Carrega em **Abrir o Developer Portal** (ou vai a <https://discord.com/developers/applications>)
   e entra com a tua conta do Discord.
3. Carrega em **New Application**, escreve o nome `FreeDeck`, aceita os termos e carrega em **Create**.
4. No menu da esquerda, abre **OAuth2**.
5. Copia o **Client ID** e cola-o na caixa **Client ID** do FreeDeck.
6. Carrega em **Reset Secret** → confirma → copia o **Client Secret** e cola-o na caixa **Client Secret**.
   ⚠️ O secret só aparece uma vez. Se o perderes, carrega outra vez em Reset Secret.
7. Ainda em **OAuth2**, na parte **Redirects**: carrega em **Add Redirect**, escreve `http://localhost`
   (há um botão no FreeDeck para o copiar) e carrega em **Save Changes** (barra verde em baixo).
8. No FreeDeck, carrega em **Guardar e ligar**.
9. No Discord aparece um pedido do **FreeDeck** → carrega em **Autorizar**.
10. A janela do FreeDeck fica com um ponto verde: "Ligado ao Discord como …". Já está!
    No telemóvel, abre o separador **Discord** em baixo.

## Se algo correr mal

| O que aparece | O que fazer |
|---|---|
| "O Client ID não está certo" | Copia outra vez o Client ID do separador OAuth2 (só algarismos). |
| "O Client Secret não está certo" | Carrega em Reset Secret, copia o novo e cola. Guardar e ligar. |
| "Falta o Redirect http://localhost" | Passo 7: confirma que escreveste `http://localhost` e carregaste em **Save Changes**. |
| "À espera do Discord" | Abre a app do Discord neste PC. |
| "A autorização foi cancelada" | Carrega em **Guardar e ligar** e desta vez em **Autorizar** no Discord. |
| O pedido não aparece no Discord | Vê se o Discord está minimizado na área junto ao relógio e abre-o. |

## Para desligar
- No FreeDeck: **Configurar Discord… → Remover ligação**.
- No Discord (opcional): **Definições → Aplicações autorizadas** → remover o FreeDeck.
- No Developer Portal (opcional): apagar a aplicação.

## Porque é que é preciso isto?
O Discord só deixa uma app controlar o micro e os volumes se for **o dono da aplicação**
(ou se a Discord a aprovar, o que não é o caso do FreeDeck). Ao criares a tua, és tu o dono.
