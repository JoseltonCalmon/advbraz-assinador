# Assinador do BrazLex

O programa que o **BrazLex** e o **Protocolar IA** usam para assinar petições com o seu certificado digital
quando ele é um **token A3, um cartão ou um certificado instalado no Windows**. É o mesmo
papel do PJeOffice: a chave do certificado nunca sai do seu computador, então a
assinatura acontece nele.

## Baixar

**[Baixar o Assinador do BrazLex para Windows](https://github.com/JoseltonCalmon/advbraz-assinador/releases/latest/download/AssinadorAdvBraz.exe)**

Windows 10 ou 11. Não precisa instalar mais nada antes.

## Instalar

1. Dê dois cliques no `AssinadorAdvBraz.exe` que você baixou.
2. Se o Windows mostrar **"O Windows protegeu o computador"**, clique em
   **Mais informações** e depois em **Executar assim mesmo**. O aviso aparece porque o
   programa ainda não tem assinatura de código; ele não indica problema no arquivo.
3. Em alguns segundos aparece **"Pronto: o Assinador do BrazLex está funcionando"**.

Não pede senha de administrador. Ele sobe sozinho sempre que o Windows inicia e
fica escondido, sem janela. Na primeira assinatura pelo site, o navegador pode
perguntar se o site pode acessar este computador: permita.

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

**Configurações do Windows → Aplicativos → Aplicativos instalados → Assinador do
BrazLex → Desinstalar.** (Até a versão 1.2.1 o nome ali era "Assinador do AdvBraz".)

## Certificado em nuvem

Quem usa certificado em nuvem não precisa deste programa quando o sistema se conecta
direto ao provedor.

## Versões

- **1.3.0**: passa a se chamar Assinador do BrazLex; abre a janelinha do código do
  aplicativo autenticador e do código por e-mail para o computador que protocola;
  aceita só certificado A3.
- **1.2.1**: arquivo menor, sem mudança no uso.
- **1.2.0**: atende também o site do Protocolar IA (protocolar.ia.br).
- **1.1.0**: primeira versão instalável.
