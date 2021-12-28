Welcome to the office-chart wiki!

This is an open source project for everyone that use node and would like to programmatically create xlsx or pptx with tables and charts.

You can use it in a docker as there is no writing to the filesystem.

you can use it in an api server by creating a buffer as response 

```js
const buffer = await gen.generate('', 'buffer');
res.setHeader( 'Content-Type': 'application/vnd.ms-excel'); // for xlsx
res.setHeader( 'Content-Type': 'application/vnd.openxmlformats-officedocument.presentationml.presentation'); // for pptx
res.setHeader( 'Content-disposition': 'attachment filename=surprise.pptx');
res.send(buffer)

```

or save to file:

```js
await gen.generate(__dirname + '/test', 'file');

```