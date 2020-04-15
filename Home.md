#### Method POST setResponseCodeWithTimeout

http://localhost:8081/wallet/setResponseCodeWithTimeout?responseCode=400&timeout=0&resetErrorCounter=false

Url params:
* int responseCode
* int timeout
* boolean resetErrorCounter

Body: empty

***

#### Method POST updateWallet

http://localhost:8081/wallet/updateWallet?appToken=0f3999b022
Url params:

String appToken
Body example:

`{
 "uid": 2126168952,
 "walletName": "GameCoin",
 "currencies": [
 {
 "name": "b",
 "value": 1,
 "expectedResult": 0
 },
 {
 "name": "e",
 "value": 1,
 "expectedResult": 0
 },
 {
 "name": "l",
 "value": 1,
 "expectedResult": 0
 }
 ],
 "generation": 0,
 "metaData": {
 "originalTimeStamp": 999,
 "sid": "string",
 "did": 999,
 "platformId": 999,
 "component": 999,
 "originType": 999,
 "originId": "string"
 }
}`
 
***
#### Method GET getCurrentErrorCounter
http://localhost:8081/wallet/getCurrentErrorCounter

Return current Error counter
***
#### Method GET getErrorTimerList

http://localhost:8081/wallet/getErrorTimerList

Return array (long) with time in miliseconds when was happened error
***
#### Method GET resetErrorTimerList

http://localhost:8081/wallet/resetErrorTimerList

Reset Error TimerList
