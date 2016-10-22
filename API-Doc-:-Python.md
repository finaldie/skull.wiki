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


### Txn.status()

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

