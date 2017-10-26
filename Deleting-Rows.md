### Rows and Conditions

When querying for rows, StackBaseCondition objects are often used to help refine results. To understand these better, [take a look at the docs for StackBaseCondition.](https://github.com/cmancushman/StackBase/wiki/Basic-Conditions)

***

### Delete a Row That Satisfies a StackBaseCondition

**Declaration**
```objective-c
-(void)deleteRowsThatSatisfyTheCondition:(StackBaseCondition *)condition completionBlock:(StackBaseEditCompletion) compBlock;
```

**Example**
```objective-c
[weakSelf.table deleteRowsThatSatisfyTheCondition:[StackBaseCondition columnWithName:@"id" isEqualTo:@3] 
completionBlock:^(BOOL success, NSString *responseMessage) {
    
    if(success){
        
        NSLog(@"Update Successful.");
        
    }else{
        
        NSLog(@"Update Unsuccessful: %@", responseMessage);
        
    }
    
}];
```

**Note** <br>
When passing numeric values into rows (@"example_numeric_field" : @4) or conditions ([StackBaseCondition columnWithName:@"id" isEqualTo:@1]), the numbers must be formatted as NSNumbers or be prefixed with '@' in order to be processed by the backend.

***

### Delete All Rows

**Declaration**
```objective-c
-(void)deleteAllRowsWithCompletionBlock:(StackBaseEditCompletion) compBlock;
```

**Example**
```objective-c
[weakSelf.table deleteAllRowsWithCompletionBlock:^(BOOL success, NSString *responseMessage) {
    
    if(success){
        
        NSLog(@"Operation Successful.");
        
    }else{
        
        NSLog(@"Operation Unsuccessful %@", responseMessage);
        
    }
    
    
}];
```