### Using Column Groups

When an instance of StackBaseTable is created with the ['connectToStackBaseTableWithName:'](https://github.com/cmancushman/StackBase/wiki/Adding-Tables) method, it organizes its tables into groups: 

- ```allColumns``` -- every column the table contains.

- ```dateTypeColumns``` -- every date-time column the table contains.

- ```textTypeColumnss``` -- every text column the table contains.

- ```numericTypeColumns``` -- every numeric column the table contains.

The accessor methods StackBaseTable provides

***

### Accessing All Columns

**Declarations**
```objective-c
-(NSArray<StackBaseColumn *> *)allColumns;
```

```objective-c
-(NSArray<NSString *> *)allColumnNames;
```

**Example**
```objective-c
NSArray *allColumns = [weakSelf.table allColumns];
```

***

### Accessing All Date-Time Columns

**Declarations**
```objective-c
-(NSArray<StackBaseColumn *> *)dateTypeColumns;
```
```objective-c
-(NSArray<NSString *> *)dateTypeColumnNames;
```

**Example**
```objective-c
NSArray *dateTimeColumns = [weakSelf.table dateTypeColumns];
```

***

### Accessing All Text Columns

**Declarations**
```objective-c
-(NSArray<StackBaseColumn *> *)textTypeColumns;
```
```objective-c
-(NSArray<NSString *> *)textTypeColumnNames;
```

**Example**
```objective-c
NSArray *textColumns = [weakSelf.table textTypeColumns];
```

***

### Accessing All Numeric Columns

**Declarations**
```objective-c
-(NSArray<StackBaseColumn *> *)numericTypeColumns;
```
```objective-c
-(NSArray<NSString *> *)numericTypeColumnNames;
```

**Example**
```objective-c
NSArray *numericColumns = [weakSelf.table numericTypeColumns];
```

***

### Checking if a Column Exists

**Declarations**
```objective-c
-(BOOL)columnExistsWithName:(NSString *)name;
```

**Example**
```objective-c
if([weakSelf.table columnExistsWithName:@"Name"]){
    
    NSLog(@"Column Exists!");
    
}
```

*** 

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