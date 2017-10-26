### How To Instantiate Columns

### Instantiate Text Column

**Declaration**
```objective-c
+(instancetype)textColumnWithName:(NSString *)name
```

### Instantiate Numeric Column

**Declaration**
```objective-c
+(instancetype)numericColumnWithName:(NSString *)name shouldBeUnsigned:(BOOL)isUnsigned;
```

### Instantiate Date-Time Column

**Declaration**
```objective-c
+(instancetype)dateTimeColumnWithName:(NSString *)name type:(StackBaseDateTimeType *)type;
```