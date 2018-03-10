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
Besides `module_init` and `module_release`, all other `module_` callbacks will get the `Txn` Object as a parameter. Txn means the _Transaction_ object, which is used for:
* Get/set transaction shared data
* Identify the transaction status
* Communicate with _Service_

### Txn.data
```cpp
google::protobuf::Message& data();
``` 

This API return the transaction shared data, users should convert it to the original type they defined or the behavior is undefined.

### Txn.status
```cpp
Status status() const;
```

This API return the status in currently, values are:
* TXN_OK: No errors, everything is good.
* TXN_ERROR: Error occurred, so users should prepare to construct error response then.
* TXN_TIMEOUT: Timeout occurred if users configure a `timeout` item in `workflow`.

### Txn.iocall
```cpp
IOStatus iocall (const std::string& serviceName, const std::string& apiName, const google::protobuf::Message& request);
IOStatus iocall (const std::string& serviceName, const std::string& apiName, const google::protobuf::Message& request, ApiCB cb);
IOStatus iocall (const std::string& serviceName, const std::string& apiName, const google::protobuf::Message& request, int bioIdx, ApiCB cb);
```

Use these APIs to initiate a I/O call to a service.
* When calling the `iocall` without `ApiCB` parameter, which means this is not a pending iocall, the workflow will continue run next module and won't pending on the iocall be finished.
* When calling the `iocall` with `ApiCB` parameter, which means this is a pending iocall, the workflow won't run next until the iocall be finished, and the `ApiCB` will be triggered after that.
* When calling the `iocall` with `ApiCB` and `bioIdx`, which means it's a pending iocall and it will be ran in a background I/O thread(index is `bioIdx`). And for the `bioIdx`, the different value means:
  - `< 0` : Random pick up a background I/O thread to run
  - `= 0` : Do not use background IO thread
  - `> 0` : Run on the index of background I/O thread

Return value:
The `IOStatus` be returned, and this is a enumeration type, handle it case by case:
* OK
* ERROR_SRVNAME: The input service name is incorrect
* ERROR_APINAME: The input api name is incorrect
* ERROR_STATE: The `iocall` cannot be called here
* ERROR_BIO: The `bioIdx` parameter cannot find a valid background I/O thread
* ERROR_SRVBUSY: Service is busy right now, try it later

## TxnData
Header File: `skullcpp/txndata.h`.

`TxnData` is a parameter in `module_pack` phase, users use it to send the response back to the client.

### TxnData.append
```cpp
void append(const void* data, size_t sz);
void append(const std::string& data);
```

Append raw `void*` data with specific `size` or just give a string data here. 

## Logger
Header File: `skullcpp/logger.h`.<br>

### Logger Macros
```cpp
SKULLCPP_LOG_TRACE(msg);
SKULLCPP_LOG_DEBUG(msg);
SKULLCPP_LOG_INFO(code, msg);
SKULLCPP_LOG_WARN(code, msg, suggestion);
SKULLCPP_LOG_ERROR(code, msg, solution);
SKULLCPP_LOG_FATAL(code, msg, solution);
```

For trace and debug levels, there is no need to define a code for the logging, but for all other levels, users must define a unique code for each type of logging.<br>
Additionally for _warn_, _error_ and _fatal_ levels, users also needs to write the suggestion/solution for the logging.

Why need that? We saw a lot of log content contain too many useless information for the analysis or debugging, so force users write the right solution in right place is really useful when the problem happens.

## Service
Header File: `skullcpp/service.h`.

_Service_ is the data container, in generally users use it for data fetching/updating/calculation, etc. _Service_ is standalone, it cannot talk to other services, and _Module_ can talk to multiple services if needed.

### Service.get
```cpp
ServiceData* get();
const ServiceData* get() const;
```

Get the constant or mutable service data.

### Service.set
```cpp
void set(ServiceData* data);
```

Set a service data into _Service_.

### Service.createJob
```cpp
int createJob(JobR, JobError) const;
int createJob(uint32_t delayed, JobR, JobError) const;

int createJob(JobNPR, JobNPError) const;
int createJob(int bioIdx, JobNPR, JobNPError) const;
int createJob(uint32_t delayed, JobNPR, JobNPError) const;
int createJob(uint32_t delayed, int bioIdx, JobNPR, JobNPError) const;

/********************************************************************/

int createJob(JobW, JobError) const;
int createJob(uint32_t delayed, JobW, JobError) const;

int createJob(JobNPW, JobNPError) const;
int createJob(int bioIdx, JobNPW, JobNPError) const;
int createJob(uint32_t delayed, JobNPW, JobNPError) const;
int createJob(uint32_t delayed, int bioIdx, JobNPW, JobNPError) const;
```

Users can create a service job for reading or writing the data after a specific time(milliseconds). And this job also can be ran in background IO thread if it's with really complex/heavy calculation and no latency required. Also a service job can be a pending or non-pending job, which means a pending service job will defer the `iocall` to be finished until the service job be completed.

Basically:
* If users want to create pending job, use `JobR` or `JobW` to hold the function. If non-pending, use `JobNPR` or `JobNPW`.
* If users want to create reading job, use `JobR` or `JobNPR`. For writing job, use `JobW` or `JobNPW`.
* Pass the `delayed`(unit millisecond) and `bioIdx` if needed.

**Useful Macros:**
Use these macros to make a Service::Job easier, but users still can use _lambda_ instead

```cpp
#define skull_BindSvcJobR(f, ...) \
    (skullcpp::Service::JobR) \
    std::bind(f, std::placeholders::_1, std::placeholders::_2, ##__VA_ARGS__)

#define skull_BindSvcJobW(f, ...) \
    (skullcpp::Service::JobW) \
    std::bind(f, std::placeholders::_1, std::placeholders::_2, ##__VA_ARGS__)

#define skull_BindSvcJobError skull_BindSvcJobR

#define skull_BindSvcJobNPR(f, ...) \
    (skullcpp::Service::JobNPR) \
    std::bind(f, std::placeholders::_1, ##__VA_ARGS__)

#define skull_BindSvcJobNPW(f, ...) \
    (skullcpp::Service::JobNPW) \
    std::bind(f, std::placeholders::_1, ##__VA_ARGS__)

#define skull_BindSvcJobNPError skull_BindSvcJobNPR
```

### ServiceApiData.request
```cpp
const google::protobuf::Message& request() const;
```

The `ServiceApiData` is used in _EPClient_ callback, when got a endpoint response, then the endpoint callback will be triggered, which include this `ServiceApiData`, users could use it to access the original service iocall's data, like the request or response.

Here, this API return the service iocall's request message.

### ServiceApiData.response
```cpp
google::protobuf::Message& response() const;
```

This API return the service iocall's response message, users could change it if needed.

### ServiceApiData.valid
```cpp
bool valid() const;
```

Return whether this object is valid.

## Endpoint
Header File: `skullcpp/ep.h`.

Endpoint client is used for communicating to a 3rd server, users can specific use `TCP` or `UDP` transportation protocol. Each endpoint client will hold a tcp connection (for UDP no need), and the working model is **request only** or **request-response**, it's like a ATM machine, insert a card, then get the money, and we cannot get money without insert a card.

### EPClient.setType
```cpp
void setType(Type type);
```

Set `TCP` or `UDP` for this endpoint client.

### EPClient.setPort
```cpp
void setPort(in_port_t port);
```

Set target port for the connection.

### EPClient.setIP
```cpp
void setIP(const std::string& ip);
```

Set a Internet Protocol address (IPv4 only currently)

### EPClient.setTimeout
```cpp
void setTimeout(int timeout);
```

Set a timeout (unit millisecond) for the client, it's used for sending and receiving data phase.

### EPClient.setUnpack
```cpp
void setUnpack(UnpackFn unpackFn);
```

Set a `Unpack Function` to parse the response if needed, the prototype of this function is:
```cpp
ssize_t ep_unpack(const void* data, size_t len);
```

Return values:
* < 0: Error occurred
* = 0: The response data has not finished yet
* > 0: The return value means the bytes should be consumed, and the response data has been finished.

If the return value > 0, then the endpoint callback will be triggered by then.

### EPClient.send
```cpp
Status send(const Service&, const void* data, size_t dataSz, EpCb cb) const;
Status send(const Service&, const std::string& data, EpCb cb) const;

Status send(const Service&, const void* data, size_t dataSz, EpNPCb cb) const;
Status send(const Service&, const std::string& data, EpNPCb cb) const;

Status send(const Service&, const void* data, size_t dataSz) const;
Status send(const Service&, const std::string& data) const;
```

Like the service job, endpoint send call also can be a pending or non-pending call, which means if initiate a pending endpoint call, then the service iocall completion will be deferred until the endpoint call be finished.

And if users do not pass a endpoint callback here, the intent is initiating a _non-pending_ _request only_ endpoint call.

**Useful Macros:**
Users can use these macro to make a unpack/epCb callback easily. And users still can use *lambda* instead.

```cpp
#define skull_BindEpUnpack(f, ...) \
    (skullcpp::EPClient::UnpackFn) \
    std::bind(f, std::placeholders::_1, std::placeholders::_2, ##__VA_ARGS__)

#define skull_BindEpCb(f, ...) \
    (skullcpp::EPClient::EpCb) \
    std::bind(f, std::placeholders::_1, std::placeholders::_2, ##__VA_ARGS__)

#define skull_BindEpNPCb(f, ...) \
    (skullcpp::EPClient::EpNPCb) \
    std::bind(f, std::placeholders::_1, std::placeholders::_2, ##__VA_ARGS__)
```

## UnitTest
Header File: `skullcpp/unittest.h`.

For _Cpp_ code, unit test is really really necessary, use it to detect basic logic error or memory corruption. The examples can refer to [How To Test][1]

### UTModule Constructor
```cpp
UTModule(const std::string& moduleName, const std::string& idlName, const std::string& configName);
```

Create a UT Module with the _module name_, _transcation shared data IDL_ and _config file name_.

### UTModule.run
```cpp
bool run();
```

Start the testing for this module.

### UTModule.pushServiceCall
```cpp
bool pushServiceCall(const std::string& svcName, const std::string& apiName,
                     const google::protobuf::Message& response);
```

If the module contain some service iocalls, to mock the service, we can use this API to create some fake iocall responses. The order of the response pushing should be the same as the module expected.

### UTModule.setTxnSharedData
```cpp
void setTxnSharedData(const google::protobuf::Message&);
```

This API is used for set the transaction shared data.

### UTModule.getTxnSharedData
```cpp
google::protobuf::Message& getTxnSharedData();
const google::protobuf::Message& getTxnSharedData() const;
```

Get the constant or mutable transaction shared data.

### UTService.run
```cpp
void run(const std::string& apiName, const google::protobuf::Message& req,
         google::protobuf::Message& resp);
```

Service testing is focus on the service api level, calling this API with _apiName_, _request message_ and an empty response message, then the response message will be filled by this service api logic. After that validate the _response message_ whether or not is as users expected.

### UTService.name
```cpp
const std::string& name() const;
```

Return the name of the service.

[1]: https://github.com/finaldie/skull/wiki/How-To-Test