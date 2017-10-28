### Utilizing Column Groups

Column groups can help make running commands more intuitive. They can be passed as search parameters for queries, or removed all at the same time.

**Examples**
```objective-c
[weakSelf.table getFirst:3 rowsWhere:[StackBaseCondition columnsWithNames:[weakSelf.table textTypeColumnNames] matchPhrase:@"donut"] completionBlock:^(BOOL success, NSString *responseMessage, NSArray<NSDictionary *> *responseTable) {
    
    for(NSDictionary *row in responseTable){
        
        NSLog(@"row %ld: %@", ([responseTable indexOfObject:row] + 1), row);
        
    }
    
}];
```
```objective-c
[weakSelf.table removeColumns:[weakSelf.table numericTypeColumns] completionBlock:^(BOOL success, NSString *responseMessage) {
    
    if(success){
        
        NSLog(@"Operation Successful.");
        
    }else{
        
        NSLog(@"Operation Unsuccessful: %@", responseMessage);
        
    }
    
}];
```