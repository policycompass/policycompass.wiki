### Indexing using Search Manager API
* All indexing services are described in
```shell
  http://localhost:8000/api/v1/searchmanager/
```

* To index all documents of all item types (metrics,visualizations,events) type 
```shell
  curl -XPOST 'http://localhost:8000/api/v1/searchmanager/rebuildindex'
```
* To index all documents but only specific item type (metrics,visualizations or events) type 
```shell
  curl -XPOST 'http://localhost:8000/api/v1/searchmanager/rebuildindex_<itemtype>'
```
* For instance to index metrics only
```shell
  curl -XPOST 'http://localhost:8000/api/v1/searchmanager/rebuildindex_metric'
```

### Create or update the index of a specific item using web services
* When you create / update an item you can call the following methods afterwards to update the search index
```shell
  curl -XPOST 'http://localhost:8000/api/v1/searchmanager/updateindexitem/<itemtype>/<itemid>
```
where <itemtype> is either 'metric','visualization' or 'event' and itemid the id of your created / updated object

* For instance to update the index of metric with id 26
```shell
  curl -XPOST 'http://localhost:8000/api/v1/searchmanager/updateindexitem/metric/26
```

### Delete the index of a specific item using web services
* When you delete an item in your database you can call the following methods afterwards to delete also the search index of that particular object
```shell
  curl -XPOST 'http://localhost:8000/api/v1/searchmanager/deleteindexitem/<itemtype>/<itemid>
```
where <itemtype> is either 'metric','visualization' or 'event' and itemid the id of your created / updated object

* For instance to delete the index of metric with id 26
```shell
  curl -XPOST 'http://localhost:8000/api/v1/searchmanager/deleteindexitem/metric/26