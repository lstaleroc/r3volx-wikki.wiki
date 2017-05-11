# Issues

## *_DT_CellIndex* issue. 
1. Check the _datatables_basic.js_
1. Check the follow code:
```
    // Setting datatable defaults
    $.extend( $.fn.dataTable.defaults, {
        autoWidth: false,
        columnDefs: [{ 
            orderable: false,
            width: '100px',
            targets: [ 4 ]
        }],
```

The _targets_ value is the min column number datatables will support. Keep in mind that value 4 == 5 min rows.