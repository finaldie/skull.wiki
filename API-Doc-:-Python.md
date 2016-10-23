## API for Python
_Skull_ do not support _Python_ service, so only module related APIs provided.

Indexes:
* Txn
* TxnData
* Logger
* Http Request/Response

## Txn
API Module: `skullpy.txn`

### Txn.data()
Return the transaction shared data, this data has been converted to the correct type already.

### Txn.status()
This API return the status in currently, values are:
* TXN_OK: No errors, everything is good.
* TXN_ERROR: Error occurred, so user should prepare to construct error response then.
* TXN_TIMEOUT: Timeout occurred if user configure a `timeout` item in `workflow`.

### Txn.iocall(service_name, api_name, request_msg, bio_idx=None, api_cb=None)

## TxnData
API Module: `skullpy.txndata`

### TxnData.append(data)

## Logger
API Module: `skullpy.logger`

```python
logger.trace(msg)
logger.debug(msg)
logger.info(code, msg)
logger.warn(code, msg, suggestion)
logger.error(code, msg, solution)
logger.fatal(code, msg, solution)
```

## Http Request/Response
API Module: `skullpy.http`

### http.Request(data)

### http.Request.parse()

### http.Request.getEnv()

### http.Response.getFullContent()

