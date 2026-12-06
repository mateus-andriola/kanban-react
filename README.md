# Kanban React

Aplicação de quadro Kanban interativo com drag-and-drop desenvolvida em **React**, **TypeScript**, **Vite** e **Sass (SCSS)**.

## Arquitetura e Componentes

- `DragProvider` / `useDrag`: contexto e hook responsável pelo estado de arrastar e soltar cartões entre colunas.
- `Board`: organização das colunas do quadro Kanban.
- `Dropzone`: área de destino para soltar os cartões arrastados.
- `Card`: representação visual de cada tarefa.
- `Form`: formulário para criação de novos cartões.

## Como Executar

```bash
yarn install
yarn dev
```

### Build de Produção

```bash
yarn build
yarn preview
```

## Segurança

Aplicação frontend client-side sem camada própria de criptografia assimétrica (sem uso de chaves RSA).
