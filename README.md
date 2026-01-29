# Geração de fsdata_custom.c

Este guia descreve como compilar o `makefsdata` e gerar um `fsdata_custom.c` a partir de uma pasta com arquivos HTML/estáticos.

## 1) Compilar o makefsdata.exe

Use o comando abaixo, ajustando os caminhos conforme seu ambiente. **Substitua os placeholders entre `< >`**.

```
<MinGW_GCC_PATH>\gcc.exe -Wall -Wextra -g3 \
  -I<PATH_LWIP_SRC>\include \
  -I<PATH_LWIP_SYSTEM> \
  -I<PATH_LWIP_TEST_UNIT> \
  <PATH_LWIP_HTTP>\makefsdata\makefsdata.c \
  -o <PATH_LWIP_HTTP>\makefsdata\output\makefsdata.exe
```

**Placeholders sugeridos:**
- `<MinGW_GCC_PATH>`: pasta do MinGW (ex.: `C:\MinGW\bin`)
- `<PATH_LWIP_SRC>`: `...\Middlewares\Third_Party\LwIP\src`
- `<PATH_LWIP_SYSTEM>`: `...\Middlewares\Third_Party\LwIP\system`
- `<PATH_LWIP_TEST_UNIT>`: `...\Middlewares\Third_Party\LwIP\test\unit`
- `<PATH_LWIP_HTTP>`: `...\Middlewares\Third_Party\LwIP\src\apps\http`

## 2) Gerar o fsdata_custom.c

Após compilar, execute o `makefsdata.exe` apontando para a pasta com os arquivos estáticos:

```
<PATH_MAKEFSDATA_EXE> <PASTA_SITE> -f:<OUTPUT_FSDATA>
```

**Exemplo genérico:**
```
<PATH_LWIP_HTTP>\makefsdata\output\makefsdata.exe \
  <PASTA_SITE> \
  -f:<PASTA_SITE>\fsdata_custom.c
```

**Placeholders sugeridos:**
- `<PATH_MAKEFSDATA_EXE>`: caminho completo para `makefsdata.exe`
- `<PASTA_SITE>`: pasta com HTML/CSS/JS/IMG (ex.: `C:\meu_site`)
- `<OUTPUT_FSDATA>`: arquivo de saída (ex.: `C:\meu_site\fsdata_custom.c`)

## Observações

- Garanta que a pasta `<PASTA_SITE>` contenha os arquivos estáticos (ex.: `index.html`, `style.css`, imagens, etc.).
- O arquivo `fsdata_custom.c` gerado deve ser incluído no projeto LwIP/HTTPD conforme sua configuração.
