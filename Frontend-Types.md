Frontend types are located in `src/types/`. There are basic types and application types.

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

## Other Types

W.I.P.