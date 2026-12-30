**Português** · [English](README.en.md)

# Gerenciador de Tarefas

Aplicação web para organizar tarefas, feita com **React** e **Tailwind CSS**. As tarefas ficam salvas no navegador e continuam lá depois de recarregar a página.

Projeto de estudo, desenvolvido acompanhando uma aula de **Felipe Rocha**.

## Funcionalidades

- Adicionar tarefas com título e descrição (os dois são obrigatórios)
- Marcar e desmarcar como concluída
- Excluir tarefas
- Abrir uma página com os detalhes de cada tarefa
- Salvar tudo no `localStorage`, sem banco de dados nem back-end

## Tecnologias

| Tecnologia | Para que serve no projeto |
| --- | --- |
| React 18 | Interface em componentes |
| React Router | Navegação entre a lista e os detalhes |
| Tailwind CSS | Estilização |
| Vite | Servidor de desenvolvimento e build |
| Lucide React | Ícones |
| UUID | Identificador único de cada tarefa |

## Como executar

Você precisa do Node.js 18 ou superior.

```bash
git clone https://github.com/eubastosdev/gerenciador_de_tarefas.git
cd gerenciador_de_tarefas
npm install
npm run dev
```

Abra o endereço mostrado no terminal, normalmente `http://localhost:5173`.

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Mostra localmente a versão de produção |
| `npm run lint` | Verifica o código com ESLint |

## Estrutura

```text
src/
├── main.jsx             Rotas da aplicação
├── App.jsx              Estado das tarefas e gravação no localStorage
├── components/
│   ├── AddTask.jsx      Formulário de nova tarefa
│   ├── Tasks.jsx        Lista de tarefas
│   ├── Button.jsx
│   ├── Input.jsx
│   └── Title.jsx
└── pages/
    └── TaskPage.jsx     Detalhes da tarefa
```

## O que pratiquei

- Componentes reutilizáveis e `props`
- Estado com `useState` e efeitos com `useEffect`
- Atualização imutável de listas com `map`, `filter` e spread
- Renderização condicional
- Navegação com `useNavigate` e leitura da URL com `useSearchParams`
- Persistência com `localStorage`

## Próximos passos

- [ ] Editar uma tarefa existente
- [ ] Filtrar por pendentes e concluídas
- [ ] Adaptar a largura fixa de 500 px a telas pequenas
- [ ] Escrever testes dos componentes

## Créditos

A proposta e a estrutura original são de **Felipe Rocha**, que conduziu a aula usada como base.

## Autor

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
