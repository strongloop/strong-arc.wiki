This should be updated as we find things that break often. It should also be used as a starting point to implement automated tests.

## Startup

1. In a new terminal window, run the following.

```sh
mkdir sandbox
cd sandbox
slc loopback # choose defaults
slc studio
```

2. Verify a browser can navigate to the URL printed in the console.

## Data Source Creation

1. Run through **Startup**.
2. Click new data source in the bottom left.
3. Set a name eg. `my data source`
4. Save
5. Verify `server/server/datasources.json` was created.
6. Verify JSON is well formed.

## Model Creation

1. Run through **Startup**.
2. Click new model in the bottom left.
3. Set a name eg. `foo bar baz`
4. Save
5. Verify `common/models/foo-bar-baz.json` was created.
6. Verify JSON is well formed.

