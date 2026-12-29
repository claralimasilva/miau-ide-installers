# Miau IDE 🐾

Instaladores oficiais da Miau IDE para Fedora 45 (x86_64).

## Instalar ou atualizar

Salve seu trabalho e feche a Miau IDE se ela estiver aberta. No terminal, execute:

```bash
sudo dnf install https://github.com/claralimasilva/miau-ide-installers/releases/latest/download/miau-ide-fedora-x86_64.rpm
```

O mesmo comando instala a IDE pela primeira vez ou atualiza para a versão mais recente disponível. Depois, abra **Miau IDE** no menu de aplicativos. Na primeira abertura, se o VSCodium não estiver instalado, a IDE oferece o download do motor oficial.

## Verificar a integridade do instalador

Na [página da última versão](https://github.com/claralimasilva/miau-ide-installers/releases/latest), baixe o arquivo `miau-ide-fedora-x86_64.rpm` e o `SHA256SUMS` para a mesma pasta. No terminal, execute:

```bash
sha256sum -c SHA256SUMS
```

Se o resultado for `OK`, instale o arquivo:

```bash
sudo dnf install ./miau-ide-fedora-x86_64.rpm
```

[Ver todas as versões](https://github.com/claralimasilva/miau-ide-installers/releases).

Este repositório contém os instaladores distribuídos pelo GitHub Releases. Para atualizar, use o comando acima novamente; não é necessário configurar o COPR.
