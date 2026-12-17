# DSMeta • Sales Dashboard Layout

**English** · [Português](./README.pt-BR.md)

## About

A standalone sales dashboard layout explores how much of a sales table fits on different screens. Resize the page to see which columns remain visible.

## Screenshots across devices

![DSMeta • Sales Dashboard Layout · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Mobile |
| --- | --- |
| ![DSMeta • Sales Dashboard Layout · Tablet](./docs/screenshots/tablet.jpg) | ![DSMeta • Sales Dashboard Layout · Mobile](./docs/screenshots/mobile.jpg) |

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`index.html`](./index.html) | Defines the date inputs, sample sales rows, and notification icons. Values are part of the HTML. |
| [`styles.css`](./styles.css) | Media queries progressively reveal columns as the viewport grows. |

## How to test locally

From the repository root, serve the files with Python 3 and open <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Narrow the viewport and observe how the sales table hides lower-priority columns.
