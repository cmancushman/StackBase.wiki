### Using Column Groups

When an instance of StackBaseTable is created with the ['connectToStackBaseTableWithName:'](https://github.com/cmancushman/StackBase/wiki/Adding-Tables) method, it organizes its tables into groups: 

- ```allColumns``` -- every column the table contains.

- ```dateTypeColumns``` -- every date-time column the table contains.

- ```textTypeColumnss``` -- every text column the table contains.

- ```numericTypeColumns``` -- every numeric column the table contains.

***

### Accessing All Columns

```objective-c
-(NSArray<StackBaseColumn *> *)allColumns;
```

```objective-c
-(NSArray<NSString *> *)allColumnNames;
```

***

### Accessing All Date-Time Columns

```objective-c
-(NSArray<StackBaseColumn *> *)dateTypeColumns;
```
```objective-c
-(NSArray<NSString *> *)dateTypeColumnNames;
```

***

### Accessing All Text Columns

```objective-c
-(NSArray<StackBaseColumn *> *)textTypeColumns;
```
```objective-c
-(NSArray<NSString *> *)textTypeColumnNames;
```

***

### Accessing All Numeric Columns

```objective-c
-(NSArray<StackBaseColumn *> *)numericTypeColumns;
```
```objective-c
-(NSArray<NSString *> *)numericTypeColumnNames;
```

***

### Checking if a Column Exists

```objective-c
-(BOOL)columnExistsWithName:(NSString *)name;
```