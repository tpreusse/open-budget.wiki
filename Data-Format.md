A small description of `bern-budget2013.json`. Below the examples contain JavaScript comments for explanation, **your JSON file should not contain those comments** (valid JS, invalid JSON).

### Basic Hierarchy
```javascript
    {
        "meta": {
            "hierarchy": ["Direktion", "Dienststelle", "Produktegruppe", "Produkt"], // used for labels in table, determined by node depth in tree
            "page_title": "Budget Bern...", // page title
            "description": "", // meta description
            "h1": "Stadt Bern", // sidebar h1
            "h2": "Produktegruppen-Budget 2013", // sidebar h2
            "data_link": "http://www.example.com/budget.pdf", // data source url
            "data_title": "Offizielles Budget-PDF", // data source link text
            "uservoice": "VsqIUopbNuYMz7cW5ucG1A", // uservoice id (optional)
            "html_class": "blue", // html css class for theming (optional)
            "gross_cost_label": "Bruttokosten", // label for costs (right side)
            "revenue_label": "Erlöse" // label for revenue (right side)
        },
        "nodes": [{
            /* node data */
        }, {
            /* node data */
        }]
    }
```

### A node
```javascript
    {
        /* this is node data */ 
        "id": "1000",
        "name": "Gemeinde und Beh\u00f6rden",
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
        "children": [/* array of node data objects */]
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
* better docu