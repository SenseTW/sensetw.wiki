Frontend types are located in `src/types/`. There are basic types and application types.

## Entry Point

The entry point of types is `src/types/index.ts`. It re-exported common types for you.

## Basic Types

Basic types are in `src/types/sense/`. A basic type describes a small data in the frontend application. It's like a class in object-oriented programming paradigm, but break into a state, some [[actions|Frontend Actions]], some helpers and a reducer to cooperate with the Redux architecture.

A simplified basic type looks like this:

```typescript
export type BoxID = string;

export enum BoxType {
  NOTE = 'NOTE',
  PROBLEM = 'PROBLEM',
  SOLUTION = 'SOLUTION',
  DEFINITION = 'DEFINITION',
  INFO = 'INFO',
}

export interface BoxData extends HasID<BoxID> {
  boxType: BoxType;
}

export const emptyBoxData: BoxData = {
  id: '0',
  boxType: BoxType.INFO,
};

const UPDATE_BOX_TYPE = 'UPDATE_BOX_TYPE';
export const updateBoxType =
  (boxType: BoxType) => ({
    type: UPDATE_BOX_TYPE as typeof UPDATE_BOX_TYPE,
    payload: { boxType }
  });

export const actions = {
  updateBoxType,
};

export type Action = ActionUnion<typeof actions>;

export const reducer = (state: BoxData = emptyBoxData, action: Action = emptyAction): BoxData => {
  switch (action.type) {
    case UPDATE_BOX_TYPE: {
      const { boxType } = action.payload;

      return {
        ...state,
        boxType,
      };
    }
    default: {
      return state;
    }
  }
};
```

`BoxData` is our type, and `boxData` is the constructor. Actions like what `updateBoxType` created for you are like messages and the `reducer` function dispatches those messages then gives the new data back to you. 

## Application Types

Application types are in `src/types/`. They are UI types and you should manipulate the frontend application by using their actions. Application type like `SenseMap`(located in `src/types/sense-map.ts`) exposes plain action constructors like `setMap`, `openInbox` and thunk action constructors like `toWholeMode`, `toNormalMode` for you.

### `session.ts`

### `account.ts`

### `sense-map.ts`

### `sense-object.ts`

* `storage.ts`
* `cached-storage.ts`

### `selection.ts`

### `object-editor.ts`

### `input.ts`

### `viewport.ts`

### `stage.ts`

### `settings.ts`

### `importer.ts`

## Other Types

### Redux Types

* `redux.ts`
* `action.ts` - See [[Frontend Actions]].
* `map-dispatch.ts` - See [[the `mapDispatch` section|Frontend Actions#mapdispatch]] in frontend actions page.
* `routes.ts`

### GraphQL Types

GraphQL types are located in `src/types/graphql`. They describe things that you get from GraphQL APIs and provide functions to transform them into basic types. They also wrap GraphQL APIs into async functions so we can use them in our thunk actions.

### hypothes.is Types (deprecated)

Hypothesis types are located in `src/types/hypothesis`. They describe web annotations and provide a function to transform them to cards. We used to use them to create cards. Now our backend will bind annotations to cards for us.

### Library Types

* `konva.ts`
* `react-google-tag-manager.d.ts`
* `redux-react-session-dist.ts`
* `semantic-ui-react-lib.ts`

Library types like `src/types/react-google-tag-manager.d.ts` or `src/types/konva.ts` describes types which are missing from [Definitely Typed][definitely-typed]. So the IDE can use them to harden our application.

[definitely-typed]: http://definitelytyped.org/

### Graphic Types

Graphic types are in `src/graphics/`. Beware it's out of `src/types/`. They are some common math structures for 2D graphics.

### Utility Types

* `data-layer.ts`
* `utils.ts`

Utility types are in `src/types/utils.ts`. We put constants and helper functions there.