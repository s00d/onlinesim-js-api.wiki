# Onlinesim JS API

Wrapper for automatic reception of SMS-messages by onlinesim.ru

## Where apikey?

You need to create an account [HERE](https://onlinesim.ru/auth/register) and go to profile to get [APIKEY](https://onlinesim.ru/v2/pages/profile)

## Installation

Require this package in your `package.json` or install it by running:
```
npm install onlinesim-js-api
```

## Basic Usage

```js
import OnlineSimDriver from "onlinesim-js-api";
...
const apikey = 'apikey';
const driver = new OnlineSimDriver(apikey)
$api - driver.{apiname}().{method}().then((result)....
```
### Params

Name | Description
| ----------------- | ------------ |
apikey | your apikey from onlinesim.ru
lang   | locale ru or en, not require
dev_id | your dev_id, not require

## API

[GetUser API](https://github.com/s00d/onlinesim-js-api/wiki/GetUser) 

[GetNumbers API](https://github.com/s00d/onlinesim-js-api/wiki/GetNumbers) 

[GetRent API](https://github.com/s00d/onlinesim-js-api/wiki/GetRent) 

[GetProxy API](https://github.com/s00d/onlinesim-js-api/wiki/GetProxy) 

[GetForward API](https://github.com/s00d/onlinesim-js-api/wiki/GetForward) 

[GetFree API](https://github.com/s00d/onlinesim-js-api/wiki/GetFree) 