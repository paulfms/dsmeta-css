# DSMeta • Sales Dashboard Layout

[English](./README.md) · **Português**

## Sobre

Layout de painel de vendas que explora quais dados de uma tabela cabem em cada tela. Redimensione a página para observar a visibilidade das colunas.

## Capturas em diferentes dispositivos

![DSMeta • Sales Dashboard Layout · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Celular |
| --- | --- |
| ![DSMeta • Sales Dashboard Layout · Tablet](./docs/screenshots/tablet.jpg) | ![DSMeta • Sales Dashboard Layout · Celular](./docs/screenshots/mobile.jpg) |

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`index.html`](./index.html) | Define campos de data, vendas de exemplo e ícones de notificação. Os valores fazem parte do HTML. |
| [`styles.css`](./styles.css) | As media queries exibem mais colunas à medida que a largura da tela aumenta. |

## Como testar localmente

Na raiz do repositório, sirva os arquivos com Python 3 e abra <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Diminua a largura da janela e observe quais colunas da tabela de vendas ficam ocultas.
