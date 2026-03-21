Tutorial: https://youtu.be/5199E50O7SI?si=uka4KazQ4u6tyDqf

## How to use

```
pnpm install
pnpm start
```

## GraphQL Playground

Open http://localhost:4000 in your browser to access the GraphQL Playground, where you can test your GraphQL queries and mutations.

### Example Query:

1. Fetch reviews for a specific author by their ID:

```graphql
query ReviewQuery($id: ID!) {
  author(id: $id) {
    name
    reviews {
      game {
        platform
      }
    }
  }
}
```

In variables, you can provide the value for `$id`:

```json
{
  "id": "1"
}
```

2. Add a new game using a mutation:

```graphql
mutation AddMutation($game: AddGameInput!) {
  addGame(game: $game) {
    id
    title
    platform
  }
}
```

In variables, you can provide the value for `$game`:

```json
{
  "game": {
    "title": "The Legend of Zelda: Breath of the Wild",
    "platform": "Nintendo Switch"
  }
}
```

3. Edit an existing game using a mutation:

```graphql
mutation EditMutation($id: ID!, $edits: EditGameInput!) {
  updateGame(id: $id, edits: $edits) {
    title
  }
}
```

In variables, you can provide the values for `$id` and `$edits`:

```json
{
  "id": "1",
  "edits": {
    "title": "The Legend of Zelda: Breath of the Wild - Updated"
  }
}
```
