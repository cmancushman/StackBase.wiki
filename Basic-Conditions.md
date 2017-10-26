### The Purpose of Conditions

Conditions, or instances of the StackBaseCondition class, are filters that refine results when searching for rows with certain traits. Using conditions allows for a large table with many rows to return a small target segment that contains records useful to the client. Conditions are necessary in order to design a scalable backend.

*** 

### Constructors of Rudimentary Conditions

**Declarations**
```objective-c
+(instancetype) columnWithName:(NSString *)columnName isEqualTo:(id)value;
```
```objective-c
+(instancetype) columnWithName:(NSString *)columnName isNotEqualTo:(id)value;
```
```objective-c
+(instancetype) columnWithName:(NSString *)columnName isGreaterThan:(NSNumber *)value;
```
```objective-c
+(instancetype) columnWithName:(NSString *)columnName isLessThan:(NSNumber *)value;
```
```objective-c
+(instancetype) columnWithName:(NSString *)columnName startsWith:(NSString *)value;
```
```objective-c
+(instancetype) columnWithName:(NSString *)columnName matchesOneOfTheseValues:(NSArray *)values;
```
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