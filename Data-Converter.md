# The Converter Query
The `convertLogEntry` query can be used to convert a log from one format to another, the query takes the following inputs:
* **conversion_type**: The type of log conversion, it's an enumerated field that takes one of the following options: `CEF_JSON, CEF_LEEF.
* **log_entry**: The log entry to be converted.


# Convert CEF to JSON
***
A query to convert provided CEF message to JSON format of the same message.

## Example Query:
```bash
curl --location 'http://localhost:8000' \
--header 'Content-Type: application/json' \
--data '{"query":"query MyQuery($logEntry: String!) {\n  convertLogEntry(requestInput: {conversionType: CEF_JSON, logEntry: $logEntry}) {\n    conversionType\n    convertedLogEntry\n    logEntry\n  }\n}","variables":{"logEntry":"CEF:0|Security|Intrusion Detection System|1.0|Alert|10|src=192.168.0.1 dst=192.168.0.2 act=blocked"}}'
```

### Example output:
```json
{
    "data": {
        "convertLogEntry": {
            "conversionType": "ConverterTypeEnum.CEF_JSON",
            "convertedLogEntry": "{'version': 'CEF:0', 'device_vendor': 'Security', 'device_product': 'Intrusion Detection System', 'device_version': '1.0', 'device_event_class_id': 'Alert', 'name': '10', 'extensions': {'src': '192.168.0.1', 'dst': '192.168.0.2', 'act': 'blocked'}}",
            "logEntry": "CEF:0|Security|Intrusion Detection System|1.0|Alert|10|src=192.168.0.1 dst=192.168.0.2 act=blocked"
        }
    }
}
```


# Convert CEF to LEEF
***
A query to convert provided CEF message to LEEF format of the same message.

## Example Query:
```bash
curl --location 'http://localhost:8000' \
--header 'Content-Type: application/json' \
--data '{"query":"query MyQuery($logEntry: String!) {\n  convertLogEntry(requestInput: {conversionType: CEF_LEEF, logEntry: $logEntry}) {\n    conversionType\n    convertedLogEntry\n    logEntry\n  }\n}","variables":{"logEntry":"CEF:0|Security|Intrusion Detection System|1.0|Alert|10|src=192.168.0.1 dst=192.168.0.2 act=blocked"}}'
```

### Example output:
```json
{
    "data": {
        "convertLogEntry": {
            "conversionType": "ConverterTypeEnum.CEF_LEEF",
            "convertedLogEntry": "LEEF=1.0!Vendor=Security!Product=Intrusion Detection System!Version=1.0!EventID=Alert!Name=10!src=192.168.0.1!dst=192.168.0.2!act=blocked",
            "logEntry": "CEF:0|Security|Intrusion Detection System|1.0|Alert|10|src=192.168.0.1 dst=192.168.0.2 act=blocked"
        }
    }
}
```