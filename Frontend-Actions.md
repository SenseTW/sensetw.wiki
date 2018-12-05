There are two kinds of Redux actions: plain actions and thunk actions.

## Plain Action

Plain actions are objects with a `type` field and a `payload` field.

```typescript
type PlainAction = {
  type: string,
  payload: any,
};
```

An ordinary plain action creator will be like:

```typescript
const SET_BASE_LEVEL = 'SET_BASE_LEVEL';
const setBaseLevel =
  (baseLevel: ZoomLevel) => ({
    type: SET_BASE_LEVEL as typeof SET_BASE_LEVEL,
    payload: { baseLevel },
  });
```

The `setBaseLevel` function is a plain action creator (or a plain action data constructor if you treat an action a type) and it returns a plain action.

## Thunk Action

Thunk actions are async functions with the ability to access current application states and dispatch other actions. A typical thunk action may look like this:

```typescript
const panToObject =
  (oid: ObjectID) =>
  async (dispatch: Dispatch, getState: GetState) => {
    const { senseObject, viewport: v } = getState();
    const { x = 0, y = 0 } = CS.getObject(senseObject, oid);
    const pt = { x: v.width / 2 - x, y: v.height / 2 - y };
    dispatch(panViewport(pt));
  };
```

If you view thunk actions as a generic type:

```typescript
type ThunkAction<T> = (dispatch: Dispatch, getState: GetState) => Promise<T>;
```

Then the type of thunk action creators is:

```
type ThunkActionCreator<T> = (...args: any[]) => ThunkAction<T>;
```