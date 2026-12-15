# Assinador do BrazLex

O programa que o **BrazLex** e o **Protocolar IA** instalam no seu computador, Windows ou Mac.
Ele assina as petições com o seu certificado digital A3 (token, cartão ou nuvem): a chave do
certificado nunca sai do seu computador, então a assinatura acontece nele. Ele também protocola
as petições: cada computador ligado à conta protocola o que você manda dele pelo site.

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

## PJe: deixe o PJeOffice aberto

Nos tribunais do PJe, a entrada e a assinatura das petições são feitas pelo PJeOffice.
Instale o PJeOffice pelo link oficial que aparece no cartão "Computador que protocola", nas
Configurações do site, e deixe-o aberto enquanto protocola. Nos
outros sistemas (eproc, Projudi e envio direto), quem assina é este programa.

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

- **1.9.33**: o nome social na qualificação da parte: a petição com o nome social e o
  nome civil entre parênteses vai ao PJe com o nome civil (o do CPF) e o nome social no
  campo "Nome social?" do cadastro da pessoa.
- **1.9.32**: o programa deixa de manter o site acordado: pergunta ao abrir, quando se
  clica em Protocolar, a cada 15 s enquanto protocola e a cada 10 minutos parado.
- **1.9.31**: no eproc do TJMG, o assunto pelo nome espera a árvore terminar de carregar.
- **1.9.30**: no PJe do TJRN, o nome do CPF passa a ser lido também no campo novo da tela
  da pessoa.
- **1.9.29**: no eproc, o assunto que é pasta na árvore dá lugar ao item de dentro dela que
  a petição também pede.
- **1.9.28**: no TJMG, o processo já migrado ao eproc que ainda aparece no PJe é procurado
  no eproc na mesma rodada.
- **1.9.27**: o cadastro recuperado do PROJUDI do TJBA segue até o fim; a descrição dos
  documentos vai sem acento.
- **1.9.26**: o cadastro "Na Fila" do PROJUDI do TJBA: o programa espera o número por até
  30 minutos e, no "Tentar de novo", recupera o cadastro em vez de começar outro.
- **1.9.25**: no PROJUDI do TJBA, o CEP geral da cidade no endereço da parte usa a rua e o
  bairro da petição.
- **1.9.24**: protocolos de tribunais diferentes vão ao mesmo tempo (até 3; todo PJe numa
  fila só, por causa do PJeOffice); no mesmo tribunal, um por vez, na ordem. Traz também a
  mudança da 1.9.23, que não saiu à parte.
- **1.9.23**: na inicial pelo eproc do TJSP, o foro da Capital sai do endereço de quem fixa
  a competência, pela consulta de competência territorial do TJSP.
- **1.9.22**: no TJMG, a intermediária de processo que nasceu no PJe vai ao PJe e, se ele já
  migrou, segue ao eproc na mesma rodada.
- **1.9.21**: no PJe, o assunto complementar que não aparece nem depois do principal fica de
  fora e o envio segue.
- **1.9.20**: no PJe, o assunto que a busca não acha é procurado de novo depois dos outros
  (o complementar só aparece depois do principal).
- **1.9.19**: na inicial pelo eproc do TJRS, o foro de Porto Alegre sai do endereço, pela
  consulta de foro competente do TJRS.
- **1.9.18**: no Mac, a assinatura espera o PIN quando o aplicativo do certificado responde
  "Password request timed out (código -6)" com a janela aberta.
- **1.9.17**: o endereço com "município sede da Comarca de ..." é lido com a cidade certa.
- **1.9.16**: no eproc do TJSP, o assunto é escolhido certo na árvore, também com
  complemento entre parênteses.
- **1.9.15**: inicial e intermediária pelo eproc do TJSP (cível e juizado).
- **1.9.14**: no PJe, a janela "Prima Facie - Validação de Integridade" depois do
  "Protocolar" é lida e o protocolo segue quando nada o impede.
- **1.9.13**: no PJe do TJPB do interior, a competência cível do art. 164 é escolhida.
- **1.9.12** e **1.9.10**: no PJe, o nome que a Receita dá com uma letra de diferença é a
  mesma pessoa e é achado no polo e nas caixas do advogado.
- **1.9.11**: no PJe, o CEP geral da cidade é escolhido quando a rua não está na lista; no
  Mac, as capturas da tela saem sem trazer o Chrome à frente.
- **1.9.9**: no PJe do TJPB, a prioridade de mais de 80 anos; no PROJUDI, o erro de tipo de
  arquivo diz qual arquivo foi.
- **1.9.8**: no PJe, a lista de sugestões do CEP que fecha antes do clique é aberta de novo.
- **1.9.7**: no PJe, a senha do PJeOffice fechada ou recusada não deixa mais o lote parado;
  no PROJUDI do TJBA, o "Confirmar" do cadastro da ação é clicado; no eproc, a seta do
  assunto recebe o clique direto.
- **1.9.6**: no cumprimento de sentença em autos apartados (TJRS), o endereço do réu que
  não está na petição também vem da petição inicial do processo de origem.
- **1.9.5**: o programa volta a ler o texto dos PDFs (o endereço da inicial do processo de
  origem e os dados das partes no eproc), que deixou de funcionar na 1.9.0.
- **1.9.4**: no cumprimento de sentença em autos apartados (TJRS), o endereço do autor que
  não está na petição vem da petição inicial do processo de origem.
- **1.9.3**: no cumprimento em autos apartados (TJRS), repete os assuntos do processo de
  origem, lidos na capa dele.
- **1.9.2**: no eproc do TJRS, o valor da causa do processo de origem é lido no quadro
  "Informações Adicionais" da capa.
- **1.9.1**: cumprimento de sentença em autos apartados no eproc do TJRS: a petição vai
  como processo novo, ligada ao processo de origem, com o valor da causa dele quando a
  petição não traz.
- **1.9.0**: o código do programa passa a ser protegido contra cópia, e a ligação do
  computador à conta fica guardada pelo próprio Windows ou Mac. Sem mudança no uso.
- **1.8.4**: no PJe, a entrada e a assinatura voltam a ser feitas pelo PJeOffice (deixe-o
  aberto). Fora do PJe nada muda.
- **1.8.3**: a juntada no PJe confere os autos mesmo quando a assinatura é pelo plantão (TJPA).
- **1.8.2**: juntada no PJe fora do expediente: assina pelo botão de plantão, sem escolher
  juiz de plantão.
- **1.8.1**: no Mac, o navegador da automação trabalha oculto e não toma mais a frente da
  tela; só aparece quando precisa de você.
- **1.8.0**: a assinatura da petição no PJe passa a ser feita pelo programa (voltou ao
  PJeOffice na 1.8.4).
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
