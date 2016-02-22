
## Overview of GigaTables API and features 

### Basic knowledge 

To create simple instance of GigaTables one should create javascript (with lniked JQuery of course) like:

```javascript
        $('#gigatable').GigaTable({
          struct: {// all in
            search: ['top', 'bottom'],
            rowsSelector: ['asc', 'top', 'bottom'],
            pagination: ['bottom']
          },
          ajax: 'gigatables.php',
          columns: [
            {data: "id"},
            {data: "desc"},
            {data: "title"},
            {data: "date"},
            {data: "types"},
            {data: "info"}
          ]
        });   
```
Where: 
- **"#gigatable"** is the id of a \<table\> tag, 
- **struct** is the basic structure of a layout with it`s features (ex.: search box, pagination etc.), 
- **ajax** element contains the main script, that will load table content
- **columns** actual columns for a table

