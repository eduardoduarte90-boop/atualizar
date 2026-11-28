# Hospedagem ClickOnce

Este repositório publica no GitHub Pages os arquivos de publicação ClickOnce
gerados pelo Visual Studio para um aplicativo Windows Forms em VB.NET.

## Endereço de publicação

Configure o endereço de instalação/atualização do ClickOnce como:

`https://eduardoduarte90-boop.github.io/atualizar/`

O nome do arquivo `.application` depende do nome do seu aplicativo. O endereço
completo de instalação será, por exemplo,
`https://eduardoduarte90-boop.github.io/atualizar/SeuAplicativo.application`.

## Como publicar ou atualizar

1. No Visual Studio, publique o aplicativo usando ClickOnce e configure o
   endereço de instalação/atualização acima antes de gerar a publicação.
2. Copie **todo o conteúdo** da pasta de publicação do ClickOnce para
   `clickonce/`, mantendo a estrutura e os nomes dos arquivos. Inclua o arquivo
   `.application`, a pasta `Application Files` e os demais arquivos gerados.
3. Envie as alterações para a branch `main`. O workflow do GitHub Actions
   publicará o conteúdo de `clickonce/` no GitHub Pages.
4. Instale o aplicativo pelo endereço do arquivo `.application`. Nas versões
   seguintes, publique com o endereço de atualização igual e envie novamente
   os arquivos de publicação para `clickonce/`.

Na primeira configuração, confirme em **Settings → Pages** que a origem de
build está definida como **GitHub Actions**. O workflow pode ser iniciado
manualmente pela aba **Actions**.

O conteúdo hospedado no GitHub Pages é público. Não publique nessa pasta
arquivos que não devam ser acessíveis publicamente.
