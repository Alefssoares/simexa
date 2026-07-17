# SiMexa (React)

Conversão do site estático **SiMexa** (HTML/CSS/JS) para uma aplicação **React + Vite**,
com rotas por página e uma integração com uma API real de exercícios.

## Como rodar

```bash
npm install
npm run dev
```

Abra o endereço mostrado no terminal (normalmente `http://localhost:5173`).

Para gerar a versão de produção:

```bash
npm run build
npm run preview
```

## Estrutura de pastas

```
simexa-react/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx              # ponto de entrada, importa os CSS globais
    ├── App.jsx               # define as rotas da aplicação
    ├── components/
    │   ├── Header.jsx        # menu de navegação (com toggle mobile em React)
    │   ├── Footer.jsx
    │   ├── ConditionCard.jsx # card de cada condição, com animação ao entrar na tela
    │   ├── MemoryGame.jsx    # jogo da memória (convertido do jogo-memoria.jsx original)
    │   └── ExerciseSuggestions.jsx  # consome a API wger em tempo real
    ├── pages/
    │   ├── Home.jsx          # antigo index.html
    │   ├── Conditions.jsx    # antigo condicoes.html (+ busca em tempo real)
    │   ├── ConditionDetails.jsx # antigo detalhes.html
    │   ├── Exercises.jsx     # antigo exercicios.html
    │   ├── About.jsx         # antigo sobre.html
    │   └── Login.jsx         # antigo login.html / login-cadastro.jsx
    ├── data/
    │   └── conditions.js     # base de dados das 15 condições (antigo detalhes.js)
    ├── services/
    │   ├── wgerApi.js         # chamadas à API pública da wger
    │   └── exerciseKeywords.js # tradução pt-BR -> termos de busca em inglês
    └── styles/
        ├── style.css          # CSS original do site, sem alterações de design
        ├── detalhes.css
        ├── login.css
        └── exercicios-api.css # estilos novos para os cards vindos da API
```

## Rotas

| Rota                     | Página                                  |
|--------------------------|------------------------------------------|
| `/`                       | Início                                   |
| `/condicoes`              | Lista de condições, com busca ao vivo    |
| `/condicoes/:slug`        | Detalhes de uma condição específica      |
| `/exercicios`              | Exercícios recomendados                  |
| `/sobre`                  | Aviso institucional                      |
| `/login`                  | Entrar / Criar conta                     |

## A API que "alavanca" o projeto: Free Exercise DB

O maior diferencial de apps de saúde/fitness modernos (Nike Training Club, Freeletics,
MyFitnessPal etc.) é ter um **banco de exercícios real, com fotos e nomes**, em vez de só
uma listinha de texto. É isso que a página de detalhes de cada condição ganhou:

- `src/services/exerciseDbApi.js` consome a **[Free Exercise DB](https://github.com/yuhonas/free-exercise-db)**,
  um banco de dados público (domínio público) com mais de 870 exercícios reais, com fotos,
  distribuído como um JSON estático hospedado no CDN raw do GitHub
  (`raw.githubusercontent.com`). Não precisa de chave de API, login nem servidor próprio —
  os arquivos já são servidos com o cabeçalho `Access-Control-Allow-Origin: *`, então o
  fetch funciona direto do navegador. Foi testado e confirmado antes de ser usado no app.
- `src/services/exerciseKeywords.js` traduz as tags em português de cada condição
  (ex.: "Caminhada", "Yoga", "Prancha") para o vocabulário em inglês do banco (nome do
  exercício e/ou categoria: cardio, strength, stretching etc.), com um fallback por
  categoria para os casos em que não existe exercício cadastrado com aquele nome exato
  (ex.: não há "dança" ou "natação" no banco, então cai para exercícios de cardio em geral).
- `src/components/ExerciseSuggestions.jsx` busca até 6 exercícios reais (com foto, nome e
  nível de dificuldade) relacionados à condição e mostra tudo em um grid, com estados de
  carregamento e erro tratados.

Como é uma chamada feita **no navegador do usuário**, não é preciso nenhuma chave de API
nem variável de ambiente — funciona assim que o app é publicado. As 15 condições do site
foram testadas e todas retornam entre 6 e 9 exercícios reais.

## Observações

- O design visual (cores, fontes, layout) foi mantido igual ao site original; a mudança
  foi estrutural: de HTML/JS soltos para componentes React com rotas.
- O jogo da memória e o login/cadastro, que já estavam em `.jsx` no projeto original,
  foram encaixados como componentes/páginas normais da aplicação, sem o carregamento
  via CDN de React/Babel (agora tudo passa pelo Vite).
- O login e cadastro continuam sendo uma simulação em memória (sem back-end real) —
  se quiser, dá pra evoluir isso depois com uma API própria (ex.: Firebase Auth,
  Supabase) para autenticação de verdade.
