### Remove a Table

**Declaration**
```objective-c
+(void)removeStackBaseTableWithName:(NSString *)name fromMySQLServerWithCompletionBlock:(StackBaseEditCompletion) compBlock;
```

**Example**
```objective-c
[StackBaseClient removeStackBaseTableWithName:@"TestTable" fromMySQLServerWithCompletionBlock:^(BOOL success, NSString *responseMessage) {
    
    if(success){
        
        NSLog(@"Deletion Successful.");
        
    }else{
        
        NSLog(@"Deletion Unsuccessful: %@", responseMessage);
        
    }
    
}];
```