### Rows and Conditions

When querying for rows, StackBaseCondition objects are often used to help refine results. To understand these better, [take a look at the docs for StackBaseCondition.](https://github.com/cmancushman/StackBase/wiki/Basic-Conditions)

***

### Get First 'n' Rows

**Declarations**
```objective-c
-(void)getFirst:(NSInteger )numberOfRows rowsWithCompletionBlock:(StackBaseQueryCompletion) compBlock;
```
```objective-c
-(void)getFirst:(NSInteger )numberOfRows rowsWhere:(StackBaseCondition *)condition completionBlock:(StackBaseQueryCompletion) compBlock;
```

**Example**
```objective-c
[weakSelf.table getFirst:3 
rowsWhere:[StackBaseCondition columnWithName:@"id" isGreaterThan:@10] 
completionBlock:^(BOOL success, NSString *responseMessage, NSArray<NSDictionary *> *responseTable) {
    
    for(NSDictionary *row in responseTable){
        
        NSLog(@"row %ld: %@", ([responseTable indexOfObject:row] + 1), row);
        
    }
    
}];
```

***

### Get First 'n' Rows Starting at Row 'x'

**Declarations**
```objective-c
-(void)getFirst:(NSInteger )numberOfRows rowsStartingAtRow:(NSInteger)startingRow completionBlock:(StackBaseQueryCompletion) compBlock;
```
```objective-c
-(void)getFirst:(NSInteger )numberOfRows rowsWhere:(StackBaseCondition *)condition startingAtRow:(NSInteger)startingRow completionBlock:(StackBaseQueryCompletion) compBlock;
```

**Example**
```objective-c
[weakSelf.table getFirst:3 
rowsWhere:[StackBaseCondition columnWithName:@"id" isGreaterThan:@10] 
startingAtRow:5 
completionBlock:^(BOOL success, NSString *responseMessage, NSArray<NSDictionary *> *responseTable) {
    
    for(NSDictionary *row in responseTable){
        
        NSLog(@"row %ld: %@", ([responseTable indexOfObject:row] + 1), row);
        
    }
    
}];
```