## API for Cpp
API Indexes:
* Txn
* TxnData
* Logger
* Service
* Endpoint
* UnitTest

All the _Cpp_ APIs are:
* Non-Blocking
* Thread-Safety

## Txn
Header File: `skullcpp/txn.h`.<br>
Besides `module_init` and `module_release`, all other `module_` callbacks will pass the `Txn` Object there as a parameter. Txn means the _Transaction_ object, which is used for:
* Get/set transaction shared data
* Identify the transaction status
* Communicate with _Service_

### Txn.data
```cpp
google::protobuf::Message& data();
``` 

### Txn.status
```cpp
Status status() const;
```

### Txn.iocall
```cpp
IOStatus iocall (const std::string& serviceName, const std::string& apiName, const google::protobuf::Message& request);
IOStatus iocall (const std::string& serviceName, const std::string& apiName, const google::protobuf::Message& request, ApiCB cb);
IOStatus iocall (const std::string& serviceName, const std::string& apiName, const google::protobuf::Message& request, int bioIdx, ApiCB cb);
```

## TxnData

### TxnData.append
```cpp
void append(const void* data, size_t sz);
void append(const std::string& data);
```

## Logger
```cpp
SKULLCPP_LOG_TRACE(msg)
SKULLCPP_LOG_DEBUG(msg)
SKULLCPP_LOG_INFO(code, msg)
SKULLCPP_LOG_WARN(code, msg, suggestion)
SKULLCPP_LOG_ERROR(code, msg, solution)
SKULLCPP_LOG_FATAL(code, msg, solution)
```

## Service

## Endpoint

## UnitTest
