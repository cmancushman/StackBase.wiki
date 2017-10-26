### List All Tables in Current Database

**Declaration**
```objective-c
+(void)getNamesOfAllStackBaseTablesWithCompletionBlock:(StackBaseTableNameCompletion) compBlock;
```

**Example**
```objective-c
[StackBaseClient getNamesOfAllStackBaseTablesWithCompletionBlock:^(BOOL success, NSString *responseMessage, NSArray<NSString *> *tableNames) {
    
    if(success){
        
        for(NSString *tableName in tableNames){
            
            NSLog(@"Table %ld: %@", [tableNames indexOfObject:tableName], tableName);
            
        }
        
    }else{
        
        NSLog(@"Operation Unsuccessful: %@", responseMessage);
        
    }
    
}];
```