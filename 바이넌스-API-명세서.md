# API 명세서

## 목차
1. 먼저 알아야 할 사항
2. ENUM 타입 설명
3. Kline/Candlestick Data API- 차트데이터에 쓸 데이터를 얻어올 API입니다.
4. Symbol Price Data API- 파라미터로 명시한 단위별로 심볼의 Price 데이터를 제공합니다.
5. Current Average Price API - 심볼의 최근 5분 사이의 평균 가격을 제공합니다.
6. Symbol Recently Trades API- 심볼의 최신 거래량과 거래 금액입니다.
7. Symbol Price Ticker API - 심볼의 가장 마지막 가격을 제공합니다.
8. Trading Day Ticker API - 이 API는 특정 거래일에 대한 가격 변동 통계를 제공합니다.
9. Symbol Book Ticker API- 매수 매도 호가에 필요한 데이터를 얻어올 API 입니다.

## 먼저 알아야할 사항
### 1. 심볼과 거래 쌍
- **심볼(SYMBOL)**: 암호화폐 거래소에서 거래되는 두 자산의 조합을 나타내는 문자열입니다. 예를 들어, BNBBTC는 바이낸스코인(BNB)과 비트코인(BTC)의 거래 쌍을 나타냅니다.
  - **BNBBTC**: 바이낸스코인(BNB)과 비트코인(BTC) 간의 거래 쌍
  - **BTCUSDT**: 비트코인(BTC)과 미국 달러 테더(USDT) 간의 거래 쌍

### 2. 기준 자산과 비교 자산
- **기준 자산(Base Asset)**: 거래에서 기준으로 삼는 자산입니다. 예를 들어, BNBBTC에서 BNB가 기준 자산입니다.
- **비교 자산(Quote Asset)**: 기준 자산의 가치를 측정하는 자산입니다. 예를 들어, BNBBTC에서 BTC가 비교 자산입니다.

### 3. 가격 요청
- **기준 자산 가격**: 비교 자산을 기준으로 기준 자산의 가격을 나타냅니다. 예를 들어, BTCUSDT는 비트코인의 가격을 미국 달러 테더(USDT) 기준으로 표시합니다.
- **심볼**: 거래소에서 사용되는 거래 쌍의 식별자입니다. 특정 심볼을 기준으로 가격, 호가, 거래량 등의 정보를 조회할 수 있습니다.

### 4. 바이낸스 API 받아오기
- 참고: [바이낸스 API 문서](https://utopia1318.tistory.com/4)

## ENUM 타입 설명
### 주문 유형 (orderTypes, type)
- **LIMIT (지정가)**: 투자자가 직접 매매하고 싶은 가격을 지정하는 주문 유형입니다.
- **MARKET (시장가)**: 현재 시장에서 형성된 최선의 가격으로 즉시 체결되는 주문 유형입니다.
- **STOP_LOSS (손절매)**: 특정 가격 이하(매도) 또는 이상(매수)으로 가격이 하락하거나 상승할 경우 자동으로 시장가 주문이 실행되는 주문 유형입니다.
- **STOP_LOSS_LIMIT (지정가 손절매)**: STOP_LOSS 주문과 LIMIT 주문을 결합한 형태로, 특정 가격에 도달하면 지정한 가격으로 매매가 실행되는 주문 유형입니다.
- **TAKE_PROFIT (익절)**: 특정 가격 이상(매도) 또는 이하(매수)로 가격이 상승하거나 하락할 경우 자동으로 시장가 주문이 실행되는 주문 유형입니다.
- **TAKE_PROFIT_LIMIT (지정가 익절)**: TAKE_PROFIT 주문과 LIMIT 주문을 결합한 형태로, 특정 가격에 도달하면 지정한 가격으로 매매가 실행되는 주문 유형입니다.
- **LIMIT_MAKER (지정가 체결 시 수수료 할인)**: LIMIT 주문의 일종으로, 호가창에 새로운 매물을 제시하여 체결될 경우 수수료를 할인받을 수 있는 주문 유형입니다.

### Rate limit intervals (interval)
- **seconds**: 1s
- **minutes**: 1m, 3m, 5m, 15m, 30m
- **hours**: 1h, 2h, 4h, 6h, 8h, 12h
- **days**: 1d, 3d
- **weeks**: 1w
- **months**: 1M

### 코인별 심볼
- **비트코인**: BCT
- **이더리움**: ETH
- **바이낸스 코인**: BNB
- **테더**: USDT
- **리플**: XRP
- **카르다노**: ADA
- **솔라나**: SOL
- **도지코인**: DOGE

사용할 화폐 기준 : USDT(미국 달러)

## Kline/Candlestick Data API
### 요청 형식
- **HTTP 메서드**: GET
- **엔드포인트**: `/api/v3/klines`

### 매개변수
| 이름      | 유형   | 필수여부 | 설명                                                     |
|-----------|--------|----------|----------------------------------------------------------|
| symbol    | STRING | YES      | 심볼                                                     |
| interval  | ENUM   | YES      | interval은 캔들의 간격 (1s, 1m, 3m, 5m, 15m, 30m, 1h 등) |
| startTime | LONG   | NO       | ms 기준의 timestamp                                      |
| endTime   | LONG   | NO       | (=)startTime                                             |
| timeZone  | STRING | NO       | Default: 0 (UTC)                                         |
| limit     | INT    | NO       | limit는 요청할 캔들 개수로 1~1000 사이의 정수 입력      |

- note: startTime이 전송되지 않으면 endTime이 가장 최근인 클라인이 반환됩니다.
- timeZone 파라미터의 지원되는 값
  - 시간과 분 (ex: -1:00, 05:45)
  - 시간만 (ex: 0, 8, 4)
- timeZone을 명시한 경우, 클라인 간격은 UTC 대신 해당 시간대로 해석됩니다.
- 이와 관계 없이 startTime과 endTime은 항상 UTC로 해석됩니다.

### 응답 예시
```json
[
    [
        1499040000000, // Kline open time
        "0.01634790", // Open price
        "0.80000000", // High price
        "0.01575800", // Low price
        "0.01577100", // Close price
        "148976.11427815", // Volume
        1499644799999, // Kline Close time
        "2434.19055334", // Quote asset volume
        308, // Number of trades
        "1756.87402397", // Taker buy base asset volume
        "28.46694368", // Taker buy quote asset volume
        "0" // Unused field, ignore.
    ]
]
```

## Symbol Price Data API
### 요청 형식
- **HTTP 메서드**: GET
- **엔드포인트**: `/api/v3/ticker`

### 매개변수
| 이름        | 유형    | 필수여부 | 설명                    |
|-------------|---------|----------|-------------------------|
| symbol      | STRING  | YES      | 단일 심볼 또는 심볼 리스트 |
| windowSize  | STRING  | NO       | 기본값: 1일, 지원되는 값: 1분, 1시간 등 |
| type        | ENUM    | NO       | 기본값: FULL, 지원되는 값: FULL, MINI |

### 응답 예시
```json
{
    "symbol":"BNBBTC",
    "priceChange":"-8.00000000",
    "priceChangePercent":"-88.889",
    "weightedAvgPrice":"2.60427807",
    "openPrice":"9.00000000",
    "highPrice":"9.00000000",
    "lowPrice":"1.00000000",
    "lastPrice":"1.00000000",
    "volume":"187.00000000",
    "quoteVolume":"487.00000000",
    "openTime":1641859200000,
    "closeTime":1642031999999,
    "firstId":0,
    "lastId":60,
    "count":61
}
```

## Current Average Price API
### 요청 형식
- **HTTP 메서드**: GET
- **엔드포인트**: `/api/v3/avgPrice`

### 매개변수
| 이름   | 유형   | 필수여부 | 설명 |
|--------|--------|----------|------|
| symbol | STRING | YES      | 심볼 |

### 응답 예시
```json
{ 
    "mins": 5, // Average price interval (in minutes)
    "price": "9.35751834", // Average price
    "closeTime": 1694061154503 // Last trade time
}
```

- `mins`: 평균 가격을 계산한 시간 간격(분)을 나타냅니다. 여기서는 5분 간격으로 평균 가격이 계산되었습니다.
- `price`: 평균 가격을 나타냅니다. 여기서는 9.35751834로, 이 시간

 간격 동안의 평균 거래 가격입니다.
- `closeTime`: 마지막 거래 시간을 밀리초 단위로 나타냅니다. 여기서는 1694061154503입니다. 이 값을 사람이 읽을 수 있는 날짜와 시간으로 변환하면, 마지막 거래가 이루어진 정확한 시간을 알 수 있습니다.

## Symbol Recently Trades API
### 요청 형식
- **HTTP 메서드**: GET
- **엔드포인트**: `/api/v3/trades`

### 매개변수
| 이름   | 유형   | 필수여부 | 설명 |
|--------|--------|----------|------|
| symbol | STRING | YES      | 심볼 |
| limit  | INT    | NO       | 받을 데이터의 개수 설정 |

### 사용 예시
- `https://data-api.binance.vision/api/v3/trades?symbol=BTCUSDT&limit=1`

## Symbol Price Ticker API
### 요청 형식
- **HTTP 메서드**: GET
- **엔드포인트**: `/api/v3/ticker/price`

### 사용 예시
1. **단일 심볼**
   - `https://api.binance.com/api/v3/ticker/price?symbol=BNBBTC`
   ```json
   {
       "symbol": "BNBBTC",
       "price": "0.00851500"
   }
   ```

2. **여러 심볼**
   - `https://api.binance.com/api/v3/ticker/price?symbols=["BTCUSDT","BNBUSDT"]`
   ```json
   [
       {
           "symbol": "BTCUSDT",
           "price": "69544.79000000"
       },
       {
           "symbol": "BNBUSDT",
           "price": "592.10000000"
       }
   ]
   ```

## Trading Day Ticker API
### 요청 형식
- **HTTP 메서드**: GET
- **엔드포인트**: `/api/v3/ticker/tradingDay`

### 매개변수
| 이름     | 유형   | 필수여부 | 설명                                                      |
|----------|--------|----------|-----------------------------------------------------------|
| symbol   | STRING | YES      | 거래 쌍의 심볼                                            |
| symbols  | STRING | NO       | 여러 심볼을 배열로 제공할 수 있습니다. 최대 100개 심볼 허용 |
| timeZone | STRING | NO       | 기본값: 0 (UTC)                                           |
| type     | ENUM   | NO       | 지원되는 값 : FULL 또는 MINI, 기본값은 FULL               |

### 응답 예시
#### 단일 심볼
```json
{ 
    "symbol": "BTCUSDT", 
    "priceChange": "-83.13000000", 
    "priceChangePercent": "-0.317", 
    "weightedAvgPrice": "26234.58803036", 
    "openPrice": "26304.80000000", 
    "highPrice": "26397.46000000", 
    "lowPrice": "26088.34000000", 
    "lastPrice": "26221.67000000", 
    "volume": "18495.35066000", 
    "quoteVolume": "485217905.04210480", 
    "openTime": 1695686400000, 
    "closeTime": 1695772799999, 
    "firstId": 3220151555, 
    "lastId": 3220849281, 
    "count": 697727 
}
```

#### 여러 심볼
```json
[ 
    { 
        "symbol": "BTCUSDT", 
        "priceChange": "-83.13000000", 
        "priceChangePercent": "-0.317", 
        "weightedAvgPrice": "26234.58803036", 
        "openPrice": "26304.80000000", 
        "highPrice": "26397.46000000", 
        "lowPrice": "26088.34000000", 
        "lastPrice": "26221.67000000", 
        "volume": "18495.35066000", 
        "quoteVolume": "485217905.04210480", 
        "openTime": 1695686400000, 
        "closeTime": 1695772799999, 
        "firstId": 3220151555, 
        "lastId": 3220849281, 
        "count": 697727 
    }, 
    { 
        "symbol": "BNBUSDT", 
        "priceChange": "2.60000000", 
        "priceChangePercent": "1.238", 
        "weightedAvgPrice": "211.92276958", 
        "openPrice": "210.00000000", 
        "highPrice": "213.70000000", 
        "lowPrice": "209.70000000", 
        "lastPrice": "212.60000000", 
        "volume": "280709.58900000", 
        "quoteVolume": "59488753.54750000", 
        "openTime": 1695686400000, 
        "closeTime": 1695772799999, 
        "firstId": 672397461, 
        "lastId": 672496158, 
        "count": 98698 
    } 
]
```

## Symbol Book Ticker API
- `/api/v3/ticker/bookTicker` 엔드포인트는 특정 심볼 또는 여러 심볼에 대한 주문장부상의 최적 가격과 수량을 제공합니다. 이를 통해 현재의 매수 및 매도 호가를 확인할 수 있습니다.

### 요청 형식
- **HTTP 메서드**: GET
- **엔드포인트**: `/api/v3/ticker/bookTicker`

### 매개변수
| 이름     | 유형   | 필수여부 | 설명                                                       |
|----------|--------|----------|------------------------------------------------------------|
| symbol   | STRING | NO       | 특정 심볼에 대한 데이터를 요청할 때 사용합니다. 예: BTCUSDT |
| symbols  | STRING | NO       | 여러 심볼에 대한 데이터를 요청할 때 사용합니다. 예: ["BTCUSDT", "BNBUSDT"] 최대 100개 심볼까지 지원됩니다. |

- 주의: symbol파라미터가 제공되지 않으면 모든 심볼의 주문서 티커 정보가 배열로 반환됩니다.

### 응답 형식
#### 단일 심볼
```json
{ 
    "symbol": "LTCBTC", 
    "bidPrice": "4.00000000", 
    "bidQty": "431.00000000", 
    "askPrice": "4.00000200", 
    "askQty": "9.00000000" 
}
```

#### 여러 심볼
```json
[ 
    { 
        "symbol": "LTCBTC", 
        "bidPrice": "4.00000000", 
        "bidQty": "431.00000000", 
        "askPrice": "4.00000200", 
        "askQty": "9.00000000" 
    },
    { 
        "symbol": "ETHBTC", 
        "bidPrice": "0.07946700", 
        "bidQty": "9.00000000",
        "askPrice": "100000.00000000", 
        "askQty": "1000.00000000" 
    }
]
```

### 요청 예시
- **단일 심볼 요청**: `https://api.binance.com/api/v3/ticker/bookTicker?symbol=BTCUSDT`
- **여러 심볼 요청**: `https://api.binance.com/api/v3/ticker/bookTicker?symbols=["BTCUSDT","BNBUSDT"]`

이 API를 통해 특정 심볼의 매수 및 매도 호가 정보를 실시간으로 확인할 수 있습니다.