# Repositório APT do DRX OS

Estrutura estática servida pelo GitHub Pages em https://draxyrius.github.io/apt

## Estado atual

Estrutura preparada, repositório ainda não ativado: faltam a chave pública `drx-os.gpg`, os índices `Packages`/`Packages.gz` e o `Release` assinado. Não crie o arquivo de fontes abaixo numa máquina em uso antes dessa publicação, porque o `apt update` vai falhar procurando índices que ainda não existem.

## Configuração no cliente (após a ativação)

Arquivo `/etc/apt/sources.list.d/drx-os.list`:

```
deb [signed-by=/usr/share/keyrings/drx-os.gpg] https://draxyrius.github.io/apt trixie main
```

A chave pública `drx-os.gpg` será publicada nesta pasta junto com os primeiros pacotes.

## Estrutura

- `pool/main/` recebe os pacotes `.deb`.
- `dists/trixie/main/binary-amd64/` recebe os índices `Packages` e `Packages.gz` gerados por `dpkg-scanpackages` ou `apt-ftparchive`.
- `dists/trixie/Release` e sua assinatura serão gerados na publicação dos pacotes.
