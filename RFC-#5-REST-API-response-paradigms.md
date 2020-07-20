## Overview
With the introduction of a REST API, there should be some form of standardization to how responses are being returned to the user so they can know what to expect. Below are the types (and forms) of responses returned, listed from the most chaotic to the least chaotic.

## Errors
Currently, the error responses are not in JSON format and is the one that needs standardizing the most.
```
rpc error: code = InvalidArgument desc = json: cannot unmarshal string into Go value of type map[string]interface {}
```

## Get (by id/mac/ip) endpoints
Get by id/mac/ip endpoint responses are also not JSON formatted and just return the object in question. This works for `hardware` since it's already JSON formatted, but getting a template or workflow by ID will return literally just the template/workflow.
```
$ curl 192.168.1.1:42114/v1/workflows/f3db5600-af86-426e-bb66-03074a2dca6d
version: "0.1"
name: hello_world_workflow
global_timeout: 600
tasks:
  - name: "hello world"
    worker: "b4:96:91:5f:a9:70"
    actions:
      - name: "hello_world"
        image: hello-world
        timeout: 60
```

## Get (all) endpoints
Get all endpoint responses are back-to-back JSON formatted strings, but the response as a whole is not in JSON format.
```
$ curl 192.168.1.1:42114/v1/workflows
{"id":"4153bd68-834d-4b62-94d2-015bb88181e0","template":"ee501bcb-84aa-4c5a-97d3-a332dfaca289","hardware":"{\"device_1\": \"b4:96:91:5f:a9:70\"}","createdAt":"2020-07-13T05:14:08.863852Z","updatedAt":"2020-07-13T05:14:08.863852Z"}
{"id":"c89a45fa-bb56-44c6-9e6c-e185cfb6468e","template":"e4da3ae4-a7b0-43ae-a6c7-18cc68ff41fd","hardware":"{\"device_1\": \"b4:96:91:5f:a9:70\"}","createdAt":"2020-07-13T07:20:44.229813Z","updatedAt":"2020-07-13T07:20:44.229813Z"}
{"id":"d5556b30-ea65-46fb-bfbc-61065c80d55b","template":"e4da3ae4-a7b0-43ae-a6c7-18cc68ff41fd","hardware":"{\"device_1\": \"b4:96:91:5f:a9:70\"}","createdAt":"2020-07-13T15:05:01.469639Z","updatedAt":"2020-07-13T15:05:01.469639Z"}
```

## Create endpoints
The create endpoints for `hardware`, `template`, and `workflow` will return a JSON formatted string with a `status`, `msg`, and `id` of the created object. 

```
{"status": "ok", "msg": "workflow created successfully", "id": "f3db5600-af86-426e-bb66-03074a2dca6d"}
```
## Delete endpoints

```
{"status": "ok", "msg": "workflow deleted successfully", "id": "f3db5600-af86-426e-bb66-03074a2dca6d"}
```
