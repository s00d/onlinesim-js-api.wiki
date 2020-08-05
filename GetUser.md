[[<< go back](https://github.com/s00d/onlinesim-js-api/wiki)]

# Methods

```js
const driver = new OnlineSimDriver('APIKEY').user().{method}();
```

# Example

```js
$request = new OnlineSimApi('apikey', 'dev_id');
const driver = new OnlineSimDriver('APIKEY');
driver.user().balance().then((result) => {
  console.log(result);
})
```

## balance  [[docs ru](https://onlinesim.ru/docs/api/ru#getbalance)] [[docs en](https://onlinesim.ru/docs/api/en#getbalance)]

Get user balance and income

***

## profile

Get User profile
