[Português](README.md) · **English**

# Task Manager

A web app for organizing tasks, built with **React** and **Tailwind CSS**. Tasks are saved in the browser and are still there after a page reload. The interface is in Portuguese.

This is a study project, built while following a class by **Felipe Rocha**.

## Features

- Add tasks with a title and description (both required)
- Mark tasks as done or not done
- Delete tasks
- Open a details page for each task
- Save everything to `localStorage`, with no database or back end

## Tech stack

| Technology | Role in the project |
| --- | --- |
| React 18 | Component-based interface |
| React Router | Navigation between the list and the details |
| Tailwind CSS | Styling |
| Vite | Development server and build |
| Lucide React | Icons |
| UUID | Unique identifier for each task |

## Getting started

You need Node.js 18 or later.

```bash
git clone https://github.com/eubastosdev/gerenciador_de_tarefas.git
cd gerenciador_de_tarefas
npm install
npm run dev
```

Open the address shown in the terminal, usually `http://localhost:5173`.

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates the production build in `dist/` |
| `npm run preview` | Serves the production build locally |
| `npm run lint` | Checks the code with ESLint |

## Project structure

```text
src/
├── main.jsx             App routes
├── App.jsx              Task state and localStorage persistence
├── components/
│   ├── AddTask.jsx      New task form
│   ├── Tasks.jsx        Task list
│   ├── Button.jsx
│   ├── Input.jsx
│   └── Title.jsx
└── pages/
    └── TaskPage.jsx     Task details
```

## What I practiced

- Reusable components and `props`
- State with `useState` and effects with `useEffect`
- Immutable list updates with `map`, `filter` and spread
- Conditional rendering
- Navigation with `useNavigate` and reading the URL with `useSearchParams`
- Persistence with `localStorage`

## Next steps

- [ ] Edit an existing task
- [ ] Filter by pending and completed
- [ ] Adapt the fixed 500 px width to small screens
- [ ] Write component tests

## Credits

The original idea and structure are by **Felipe Rocha**, who taught the class this project is based on.

## Author

**Luiz** · [GitHub](https://github.com/eubastosdev) · [LinkedIn](https://www.linkedin.com/in/luiz-pereira-3803a4335)
