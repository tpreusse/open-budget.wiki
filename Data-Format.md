A small description of `bern-budget2013.json`. Below the examples contain JavaScript comments for explanation, **your JSON file should not contain those comments** (valid JS, invalid JSON).

### Basic Hierarchy
```javascript
    {
        /* directorates */
        /* id -> node object */
        "1000": {
            /* node data */ 
            "agencies": {
                /* agencies of directorate */
                /* id -> node object */
                "010": {
                    /* node data */
                    "product_groups": {
                        /* product groups of agency */
                        /* id -> node object */
                        "PG010000": {
                            /* node data */ 
                            "products": {
                                /* products of product group */
                                /* id -> node object */
                                "P010010": {
                                    /* node data */ 
                                }
                            }
                        }
                    }
                }
            }
        }
    }
```

Currently the hierarchy is hard coded. However it won't be too much work to make it generic with a manifest in the root node, please open a issue if you want this with requirements / suggestions from your side. You can adapt the labels in `table.js:37`.

### A node
```javascript
    {
        /* this is node data */ 
        "number": "1000", // id (optional, if not present the key in the parent object is used)
        "name": "Gemeinde und Beh\u00f6rden", // name
        "acronym": "GuB", // acronym (optional, nice to have, currently not used)
        "gross_cost": {
            "budgets": { // budgets || accounts
                "2013": 865673.21, // year
                "2012": 909687.25 // year - 1
            }
        },
        "revenue": {
            "budgets": { // budgets || accounts
                "2013": 0, // year
                "2012": 0 // year - 1
            }
        }
    }
```

`revenue` and `gross_cost` is hard coded, budgets and the years can be changed in `scripts/nodes.js:41`
```javascript
    var valuesAccessorForNodeType = {
        'revenue': valuesAccessor('revenue', 'budgets', '2013', '2012'),
        'gross_cost': valuesAccessor('gross_cost', 'budgets', '2013', '2012')
    };
```

Everything else you see in `data/bern-budget2013.json` is arbitrary data that is not used at the moment.

Also note: For production you can create a cache with pre-processed values and without arbitrary data. Call `OpenBudget.nodes.createCache()` via your browser console and save the output to your data directory. See `scripts/setup.js` -> `usePreproccesedData` and `preproccesedDataUrl`.

### ToDo
* clean up
* make generic
* better docu