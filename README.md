# expressmaze

## pugmaze

The `pugmaze` app loads its rooms from MongoDB. Set `MONGODB_URI` to a
connection string that includes the database name, then start it:

```sh
cd pugmaze
npm install
MONGODB_URI='mongodb+srv://<user>:<password>@<host>/maze' npm start
```
