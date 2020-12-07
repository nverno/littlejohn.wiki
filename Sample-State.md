# Sample State

## FSP: Normalizing State Shape 

![Alt_Text](https://media.giphy.com/media/xUOxfpn7hRBX3tE2Hu/giphy.gif)

---

## Main Points: 
- Top-level estate shape - entities, ui, session, errors
- Proper way to store relational data
---
## Top Level State Shape
```js
{
  entities: {
    assets: {
      AMZN: {
        id: 1,
        symbol: 'AMZN',
        price: 3159.20,
        percentChange: 1.55,
        quantity: 2.59,
      },
      TSLA: {
        id: 100,
        symbol: 'TSLA',
        price: 598.98,
        percentChange: 0.95,
        quantity: 132.23,
      },
      // ...
    },
    lists: {
      1: {
        id: 1,
        name: 'tech'
      },
      2: {
        id: 2,
        name: 'movers'
      },
      // ...
    },
    popular: {
      1: {
        id: 1,
        name: 'tech',
      },
      3: {
        id: 3,
        name: '100 Most Popular'
      },
      // ...
    },
  },
  news: [
    {
      articleName: 'AppAcademy graduates most sought after job candidates',
      timestamp: '123456789',
      articleUrl: 'appacademy.io',
      relevantAssets: ['GOOGL'],
    },
    // ...
  ],
  session: {
    currentUser: {
      id: 1,
    }
  },
  errors: {
    user: ["username can't be blank"],
    transaction: ['insufficient funds'],
    session: ['invalid login credentials'],
  },
  ui: {
    theme: 'dark',
    expandedLists: [1, 2],
    assetDisplay: 'percent',
  }
}
```
- All relational data nested under entities
- Changes to session, ui,  errors, etc are handled by their own reducers/ slice of state

---
## Storing relational data
- Store entities by their ID
- Single source of truth for each entity
	- No duplicated data
  - No nested data
  - State shape should closely resemble schema
- Joins tables get their own slice of state
- Redux docs for normalization tips 👍
  * [normalized state shape](https://redux.js.org/recipes/structuring-reducers/normalizing-state-shape#:~:text=Note%20that%20a%20normalized%20state,passing%20all%20that%20data%20downwards.)
---
# Joins Tables Get Their Own Slice of State
### But Why???
- Recommended by the [Redux Docs][redux]
- "Any table on the backend should have a slice on the frontend"
- Avoid multiple sources of truth for relational data

[redux]:https://redux.js.org/recipes/structuringreducers/normalizingstateshape
