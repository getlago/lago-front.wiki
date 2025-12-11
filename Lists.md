<img height="300" src="images/lists.png">
<br/><br/>

In the app, all the full page lists have their pagination with infinite scroll

## Design

To respect the design conventions, you need to use the Table component

### Clickable item with dropdown menu

<img height="100" src="images/list-dropdown.png">
<br/><br/>

Items usually redirects to another page (edition/details). You can use the `Table`'s attribute `onRowActionLink`.

You need to return the string of the path to follow.

## Infinite scroll

The infinite scroll is used with a paginated query. Just wrap your list with the InfiniteScroll component as follow :

```ts
import { InfiniteScroll } from "~/components/designSystem";

const List = () => {
  const { data, error, loading, fetchMore } = useCustomersQuery({
    variables: { limit: 20 },
    notifyOnNetworkStatusChange: true, // This is needed for the "loading" to be set to "true" while fetching more
  });

  return (
    <InfiniteScroll
      onBottom={() => {
        const { currentPage = 0, totalPages = 0 } = data?.items?.metadata || {};

        currentPage < totalPages &&
          !loading &&
          fetchMore({
            variables: { page: currentPage + 1 },
          });
      }}
    >
      <Table
        // all Table props
      />
    </InfiniteScroll>
  );
};
```
