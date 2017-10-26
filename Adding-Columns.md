### How to Add Columns

In order to properly add a column, you must first instantiate an instance of StackBaseColumn using one of its specialized constructors and then add that instance to the table using the table's ```addColumns:``` method. 

### Instantiate Text Column

**Declaration**
```objective-c
+(instancetype)textColumnWithName:(NSString *)name
```

**Example**
```objective-c
[StackBaseColumn textColumnWithName:@"Name"];
```

### Instantiate Numeric Column

**Declaration**
```objective-c
+(instancetype)numericColumnWithName:(NSString *)name shouldBeUnsigned:(BOOL)isUnsigned;
```

**Example**
```objective-c
[StackBaseColumn numericColumnWithName:@"Number" shouldBeUnsigned:NO];
```

### Instantiate Date-Time Column

**Declaration**
```objective-c
+(instancetype)dateTimeColumnWithName:(NSString *)name type:(StackBaseDateTimeType *)type;
```

**Example**
```objective-c
[StackBaseColumn dateTimeColumnWithName:@"Date" type:StackBaseDateTimeTypeDATE];
```
