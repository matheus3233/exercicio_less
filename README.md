# ATV - LESS setup

Instruções rápidas para compilar o arquivo LESS para CSS.

1. Instalar dependências:

```powershell
npm install
```

2. Gerar `styles.css` a partir de `styles.less`:

```powershell
npm run build
```

Após isso, abra `index.html` no navegador — o `styles.css` será atualizado.

3. Recompilar automaticamente ao editar (`watch`):

```powershell
npm run watch
```

Esse comando mantém um processo em execução que recompila `styles.less` para `styles.css` sempre que o arquivo for salvo.
