There are two kinds of Redux actions: plain actions and thunk actions.

Plain actions are objects with a `type` field and a `payload` field. A ordinary plain action will be like:

```typescript
const SET_BASE_LEVEL = 'SET_BASE_LEVEL';
const setBaseLevel =
  (baseLevel: ZoomLevel) => ({
    type: SET_BASE_LEVEL as typeof SET_BASE_LEVEL,
    payload: { baseLevel },
  });
```

The `setBaseLevel` function is a plain action creator (or a plain action data constructor if you treat an action a type) and it returns a plain action.