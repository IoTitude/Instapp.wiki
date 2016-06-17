# BaasBox setup

## Collections

| Collection | Description | Permissions |
| :--- | :--- | :--- |
| Master | Holds all KaMU information of a city | KAAadmin: RW, Office Installer: RW |
| AdminHash | Holds a list of KAAadmin hashes | KaMU: R |
| TaskList | Field Installer specific task list | Office Installer: RW, Field Installer: R |

## Users

- KaMU
- KAAadmin
- Office Installer
- Field Installer

## Plugins

### Add KaMU to db and grant permissions to role

```javascript
http().post(function(req) {
  var doc = Box.Documents.save("collection_name", req.body)
  Box.Documents.grant("collection_name", doc.id,
  {
    roles: {
      read:["role_name"]
    }
  })
  return {status: 200, content: doc}
})
```

where `body` is a JSON document to be saved
