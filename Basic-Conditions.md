### The Purpose of Conditions

Conditions, or instances of the StackBaseCondition class, are filters that refine results when searching for rows with certain traits. Using conditions allows for a large table with many rows to return a small target segment that contains records useful to the client. Conditions are necessary in order to design a scalable backend.

*** 

### Constructors of Rudimentary Conditions

**Declarations**

1. Condition that checks if column is equal to value (NSNumber or NSString) <br>
```objective-c
+(instancetype) columnWithName:(NSString *)columnName isEqualTo:(id)value;
```

2. Condition that checks if column is not equal to value (NSNumber or NSString) <br>
```objective-c
+(instancetype) columnWithName:(NSString *)columnName isNotEqualTo:(id)value;
```
3. Condition that checks if column is greater than value (NSNumber only) <br>
```objective-c
+(instancetype) columnWithName:(NSString *)columnName isGreaterThan:(NSNumber *)value;
```
4. Condition that checks if column is less than value (NSNumber only) <br>
```objective-c
+(instancetype) columnWithName:(NSString *)columnName isLessThan:(NSNumber *)value;
```
5. Condition that checks if column starts with value (NSString only) <br>
```objective-c
+(instancetype) columnWithName:(NSString *)columnName startsWith:(NSString *)value;
```
6. Condition that checks if column is equal to one of the values in the array (NSNumbers and NSStrings) <br>
```objective-c
+(instancetype) columnWithName:(NSString *)columnName matchesOneOfTheseValues:(NSArray *)values;
```
7. Condition that checks if column isn't equal to any of the values in the array (NSNumbers and NSStrings) <br>
```objective-c
+(instancetype) columnWithName:(NSString *)columnName doesNotMatchAnyOfTheseValues:(NSArray *)values;
```

**Examples**
```objective-c
[weakSelf.table getFirst:3 
rowsWhere:[StackBaseCondition columnWithName:@"id" isGreaterThan:@10]  
completionBlock:^(BOOL success, NSString *responseMessage, NSArray<NSDictionary *> *responseTable) {
    
    for(NSDictionary *row in responseTable){
        
        NSLog(@"row %ld: %@", ([responseTable indexOfObject:row] + 1), row);
        
    }
    
}];
```
```objective-c
[weakSelf.table getFirst:3 
rowsWhere:[StackBaseCondition columnWithName:@"Name" startsWith:@"Chri"]  
completionBlock:^(BOOL success, NSString *responseMessage, NSArray<NSDictionary *> *responseTable) {
    
    for(NSDictionary *row in responseTable){
        
        NSLog(@"row %ld: %@", ([responseTable indexOfObject:row] + 1), row);
        
    }
    
}];
```
```objective-c
[weakSelf.table getFirst:3 
rowsWhere:[StackBaseCondition columnWithName:@"id" matchesOneOfTheseValues:@[@1, @3, @5]]  
completionBlock:^(BOOL success, NSString *responseMessage, NSArray<NSDictionary *> *responseTable) {
    
    for(NSDictionary *row in responseTable){
        
        NSLog(@"row %ld: %@", ([responseTable indexOfObject:row] + 1), row);
        
    }
    
}];
```
```objective-c
[weakSelf.table getFirst:3 
rowsWhere:[StackBaseCondition columnWithName:@"id" doesNotMatchAnyOfTheseValues:@[@"Dave", @"John"]]  
completionBlock:^(BOOL success, NSString *responseMessage, NSArray<NSDictionary *> *responseTable) {
    
    for(NSDictionary *row in responseTable){
        
        NSLog(@"row %ld: %@", ([responseTable indexOfObject:row] + 1), row);
        
    }
    
}];
```
**Note** <br>
When passing numeric values into rows (@"example_numeric_field" : @4) or conditions ([StackBaseCondition columnWithName:@"id" isEqualTo:@1]), the numbers must be formatted as NSNumbers or be prefixed with '@' in order to be processed by the backend.