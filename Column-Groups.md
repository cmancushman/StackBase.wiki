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
NSArray *allColumns = [self.table allColumns];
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
NSArray *dateTimeColumns = [self.table dateTypeColumns];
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
NSArray *textColumns = [self.table textTypeColumns];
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
NSArray *numericColumns = [self.table numericTypeColumns];
```

***

### Checking if a Column Exists

**Declarations**
```objective-c
-(BOOL)columnExistsWithName:(NSString *)name;
```

**Example**
```objective-c
if([self.table columnExistsWithName:@"Name"]){
    
    NSLog(@"Column Exists!");
    
}
```
