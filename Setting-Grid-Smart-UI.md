```
  app.gridReport = new window.Smart.Grid('#gridReport', {
        dataSource: [],
        appearance: {
            showColumnLines: true,
            showRowLines: true,
        },
        behavior: {
            allowColumnAutoSizeOnDoubleClick: true,
            allowColumnReorder: true,
            columnResizeMode: 'growAndShrink'
        },
        grouping: {
            enabled: true,
            //renderMode: 'compact',
            groupBar: {
                visible: true
            }
        },
        sorting: {
            enabled: true
        },        
        paging: {
            enabled: true,
            pageHierarchySize:10
        },        
        pager: {
            visible: true
        },
        selection: {
            enabled: true,
            mode: 'one'
        },
        columns: utils.columnsReport
    });

```