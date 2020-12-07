# Sample State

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
        type: 'stock',
        symbol: 'AMZN',
        price: 3159.20,
        percentChange: 1.55,
        quantity: 2.59,
      },
      TSLA: {
        id: 100,
        type: 'stock',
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
        name: 'tech',
        assets: [1, 100],
      },
      2: {
        id: 2,
        name: 'movers',
        assets: [1]
      },
      // ...
    },
    transactions: {
      1: {
        id: 1,
        transactionType: 'buy',
        amount: 2.5,
        symbol: 'AMZN',
        assetType: 'stock',
        status: 'filled',
      }
    },
    listTags: [1, 2],                             // Public lists
    news: [
      {
        articleName: 'AppAcademy graduates most sought after job candidates',
        timestamp: '123456789',
        articleUrl: 'appacademy.io',
        relevantAssets: ['GOOGL'],
      },
      // ...
    ],
  },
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
    editListModal: false,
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
