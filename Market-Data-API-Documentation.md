NOTE: you will need a valid finnhub api key ([register for one here](https://finnhub.io/)) 
and paste this key in your `api/.env` with the variable name `FINNHUBAPIKEY`

# Base URL: `/api/v1`

## Contents:
* [stock market endpoints](#stock-endpoints)
* [crypto endpoints](#crypto-endpoints)

## Stocks Endpoints: `/market/stocks`
lookup symbols, prices, news, etc.

### Symbol Lookup by exchange and/or mic
path: `/market/stocks/exchange=<exchange>&mic=<mic>`\
\
Returns a list of supported stock symbols \
Arguments:
> exchange: REQUIRED

> mic: OPTIONAL

to get a list of exchanges and mics use the following endpoints
* [mics list](#get-list-of-mics)
* [exchanges list](#get-list-of-exchanges)

### Search For a Symbol
path: `/market/stocks/search?<query>`\
\
Returns a best-match list of symbols based on the query string \
Arguments:
> query: REQUIRED

### Market News
path: `/market/stocks/news`\
\
Returns list of relevant news headlines \
Arguments: 
> NONE 

Example Response Body:
```
[
    {
        "category": "top news",
        "datetime": 1677090660,
        "headline": "The Ratings Game: Walmart is getting more popular with higher-income shoppers",
        "id": 7237190,
        "image": "https://images.mktw.net/im-729859/social",
        "related": "",
        "source": "MarketWatch",
        "summary": "With prices of goods still high, more higher-income U.S. shoppers are turning to big-box discount chain Walmart Inc. for relief.",
        "url": "https://www.marketwatch.com/story/walmart-is-getting-more-popular-with-higher-income-shoppers-f180decd"
    },
    {...}
]
```

### Company Peers
path: `` \
\
Returns a list of company peers.\
Aguments:
> symbol

Example Response:
```
```

### Quote
path: `` \
\
Returns a list of company peers.\
Aguments:
> symbol

Example Response:
```
```

### Trend Recommendations
path: `` \
\
Returns a list of company peers.\
Aguments:
> symbol

Example Response:
```
```

### List of MICS
path: `` \
\
Returns a list of company peers.\
Aguments:
> symbol

Example Response:
```
```

### List of Exchanges
path: `` \
\
Returns a list of company peers.\
Aguments:
> symbol

Example Response:
```
```


## Crypto Endpoints: `/market/crypto`

### List of Crypto Exchanges
path: `/market/crypto/exchnages`\
\
returns a list of all the suported exchanges.
Arguments: 
> NONE

### List of Crypto Symbols by Exchange
path:
