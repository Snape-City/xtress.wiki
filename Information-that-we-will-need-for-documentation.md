as of 9/18/18 - the below is what the developer will need to require in their server file in order for our test to work

`const extress = require('./extress');`

`app.use((req, res, next) => {
  extress.map(app),
  extress.routeTimer(req, res, next)
})`