### Removing Columns from a Table
**Declarations**
```objective-c
-(void)removeColumns:(NSArray<StackBaseColumn *> *)columns completionBlock:(StackBaseEditCompletion) compBlock;
```
```objective-c
-(void)removeColumnsWithNames:(NSArray<NSString *> *)columnNames completionBlock:(StackBaseEditCompletion) compBlock;
```

**Examples**
```objective-c
[weakSelf.table removeColumns:[weakSelf.table textTypeColumns] completionBlock:^(BOOL success, NSString *responseMessage) {
    
    if(success){
        
        NSLog(@"Removal Successful.");
        
    }else{
        
        NSLog(@"Removal Unsuccessful.");
        
    }
    
}];
```
```objective-c
[weakSelf.table removeColumnsWithNames:[weakSelf.table numericTypeColumnNames] completionBlock:^(BOOL success, NSString *responseMessage) {
    
    if(success){
        
        NSLog(@"Removal Successful.");
        
    }else{
        
        NSLog(@"Removal Unsuccessful.");
        
    }
    
}];
```