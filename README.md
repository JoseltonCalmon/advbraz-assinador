# Assinador do BrazLex

O programa que o **BrazLex** e o **Protocolar IA** instalam no seu computador, Windows ou Mac.
Ele assina as petições com o seu certificado digital A3 (token, cartão ou nuvem): a chave do
certificado nunca sai do seu computador, então a assinatura acontece nele. No computador que
você escolher nas Configurações, ele também protocola as petições que você manda pelo site.

## Baixar

**[Baixar o Assinador do BrazLex para Windows](https://github.com/JoseltonCalmon/advbraz-assinador/releases/latest/download/AssinadorAdvBraz.exe)**
(Windows 10 ou 11)

**[Baixar o Assinador do BrazLex para Mac](https://github.com/JoseltonCalmon/advbraz-assinador/releases/latest/download/AssinadorBrazLex-Mac.zip)**
(Mac com chip da Apple ou Intel)

Não precisa instalar mais nada antes.

## Instalar no Windows

1. Dê dois cliques no `AssinadorAdvBraz.exe` que você baixou.
2. Se o Windows mostrar **"O Windows protegeu o computador"**, clique em
   **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o
   programa ainda não tem assinatura de código; ele não indica problema no arquivo.
3. Em alguns segundos aparece **"Pronto: o Assinador do BrazLex está funcionando"**.

Não pede senha de administrador. Ele sobe sozinho sempre que o Windows inicia e
fica escondido, sem janela. Na primeira assinatura pelo site, o navegador pode
perguntar se o site pode acessar este computador: permita.

Na primeira vez ele baixa também o navegador da automação dos portais (uns 150 MB).

## Instalar no Mac

1. Abra o `AssinadorBrazLex-Mac.zip` que você baixou e dê dois cliques no `AssinadorBrazLex`.
2. Na primeira vez o Mac avisa que não pôde verificar o programa: é o aviso de todo
   programa sem a assinatura paga da Apple. Clique em **OK** (não em "Mover para o Lixo").
3. Abra os **Ajustes do Sistema**, entre em **Privacidade e Segurança**, role até
   **Segurança** e clique em **Abrir Mesmo Assim** ao lado de "AssinadorBrazLex".
   Confirme com a senha do Mac ou o Touch ID.
4. Dê dois cliques no `AssinadorBrazLex` de novo e clique em **Abrir**.

O Terminal abre e o programa se instala sozinho, sem senha de administrador, em
`~/Library/Application Support/BrazLex/Assinador`. Ele sobe sozinho com o Mac e fica
escondido. Deixe aberto o aplicativo do seu certificado (o desktopID, no certificado em
nuvem da Certisign): é ele que pede o PIN quando o programa assina.

## O que ele faz e o que não faz

- Só atende o BrazLex e o Protocolar IA: pedido de qualquer outro site é recusado.
- Não vê o seu PIN: quem pede o PIN é o próprio token ou o aplicativo do certificado,
  na janela deles.
- Não guarda nem envia documentos: recebe só o resumo de cada documento e devolve a
  assinatura.
- Só usa certificado A3 (token, cartão ou nuvem). Certificado A1 não aparece na lista.
- Quando o tribunal pede o código do aplicativo autenticador (ou o código que chega
  por e-mail), é ele que abre a janelinha para você digitar. O código serve só para
  aquela entrada e não fica guardado.

## Atualizar

Baixe o arquivo de novo pelo link acima e dê dois cliques: a versão nova substitui
a antiga.

## Desinstalar

**No Windows:** Configurações → Aplicativos → Aplicativos instalados → Assinador do
BrazLex → Desinstalar. (Até a versão 1.2.1 o nome ali era "Assinador do AdvBraz".)

**No Mac:** abra o Terminal e cole:

```
"$HOME/Library/Application Support/BrazLex/Assinador/AssinadorBrazLex" --desinstalar
```

## Certificado em nuvem

Quem usa certificado em nuvem não precisa deste programa quando o sistema se conecta
direto ao provedor.

## Versões

- **1.7.0**: a entrada no PJe pelo certificado deixa de depender do PJeOffice: o
  programa faz o papel dele no login, e o PIN é pedido no computador em que você
  clicou em Protocolar. A assinatura de documentos no PJe continua pelo PJeOffice.
- **1.6.0**: no Mac, assina com o certificado A3 (o envio direto, o .p7s do Projudi do
  TJGO e os pedidos que vêm de outro computador). No Windows nada muda.
- **1.5.0**: o código do autenticador, o código por e-mail e a assinatura do .p7s vão
  para o computador em que você clicou em Protocolar, mesmo quando outro computador
  protocola.
- **1.4.1**: o navegador da automação passa a ficar em `%USERPROFILE%\.cache\brazlex`,
  porque alguns Windows não o abriam dentro de AppData\Local. Primeira versão para Mac.
- **1.4.0**: o programa passa a protocolar as petições mandadas pelo site, no
  computador escolhido nas Configurações.
- **1.3.0**: passa a se chamar Assinador do BrazLex; abre a janelinha do código do
  aplicativo autenticador e do código por e-mail para o computador que protocola;
  aceita só certificado A3.
- **1.2.1**: arquivo menor, sem mudança no uso.
- **1.2.0**: atende também o site do Protocolar IA (protocolar.ia.br).
- **1.1.0**: primeira versão instalável.
