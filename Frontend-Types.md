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

Application types call themselves `State`s in their own files. So we list them by filenames below.

### `session.ts`

The session state uses [`redux-react-session`][redux-react-session] to preserve login information.

[redux-react-session]: https://github.com/bernabe9/redux-react-session

### `account.ts` and `auth.ts`

The account state stores the user profile.

Account actions uses functions in `auth.ts` to get auth token and user profile, and save them to the session. They also manipulate the data layer object, so [Google tag manager][gtm] can record the login state.

[gtm]: https://marketingplatform.google.com/about/tag-manager/

### `sense-map.ts`

The sense map state describes the current map page status. You can modify a map, go into a box and switch the map display mode with it. It also holds the inbox state. But the inspector state is in another file.

### `sense-object.ts`

It's the most complex object in this application. It based on the cached storage type and the cached storage type manually extends the storage type.

A storage(in `storage.ts`) is a structure to hold id-data maps of sense basic objects. It exposes actions to change them and functions to access them.

A cached storage(in `cached-storage.ts`) is a structure to hold temporary objects before commit them to the backend service. It has almost the same actions and functions of the storage.

The sense object state is a cached storage. But it also expose many thunk actions that compose cached storage actions into more useful application actions.

If you want to manipulate a cached storage, `import * as CS from 'src/types/cached-storage';`. If you want to ask the application to fetch sense objects, use sense object actions.

### `selection.ts`

The selection state records what you selected in the application. There are 4 types of selections:

* `SelectionType.MAP_BOX` 
* `SelectionType.MAP_CARD`
* `SelectionType.MAP_EDGE`
* `SelectionType.INBOX_CARD`

They are separated in their own lists so we don't have to filter them every time the UI updated. Those selection types are used in the Inspector component to choose the right content to render.

### `object-editor.ts`

The object editor is an old name of the map object inspector. It used to save the current map focus. But now the selection state handles that. It should be merged into the sense map state in the future.

### `input.ts`

The input state saves current keyboard state so we can check if the map is in the multi-selection mode.

### `viewport.ts`

The viewport state stores the current window size, the position of the viewport and the scale level. It's a mistake to not store the viewport dimension and use them to project it to the display area. The `baseLevel` is adjusted according to the viewport width. The real zoom level is `baseLevel * level`.

`prevViewport` is a link to the previous viewport. It's a lazy solution to save a viewport and restore it later. Every maps and boxes should have their own viewports in the future.

Related issues: [#237](https://github.com/SenseTW/sensetw/issues/237), [#299](https://github.com/SenseTW/sensetw/issues/237).

### `stage.ts`

The stage state stores some mouse interaction states in it. So we can check if we are dragging a map or not. It may be able to put into a component and notify the application by events later.

### `settings.ts`

The settings state saves UI states for changing password. Future setting states should be here too.

### `importer.ts` (deprecated)

The importer state stores things about fetching hypothesis annotations.

## Other Types

### Redux Types

* `redux.ts` - Exposes Redux related types for this application. Like `Dispatch` and `GetState` types.
* `action.ts` - See [[Frontend Actions]].
* `map-dispatch.ts` - See [[the mapDispatch section|Frontend Actions#mapdispatch]] in frontend actions page.
* `routes.ts` - Exposes routes and route helpers powered by [`path-to-regexp`][path-to-regexp].

[path-to-regexp]: https://github.com/pillarjs/path-to-regexp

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

* `data-layer.ts` - Exposes functions to manipulate the data layer object for [Google Tag Manager][GTM].
* `utils.ts` - Exposes constants and helper functions.

[GTM]: https://tagmanager.google.com