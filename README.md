# Photos Gallery API

Express service that stores photo records in MongoDB through Mongoose. `src/routes/photosRouter.js` defines the routes and `src/controllers/photosController.js` handles each request.

## Local development

Set `DATABASE_URI` to a test MongoDB database. The server defaults to port 8080. Use `GET /photos` to list entries, `POST /photos` to create one and `GET /photos/:id` or `DELETE /photos/:id` to work with an individual record.

```sh
npm ci
npm start
```
