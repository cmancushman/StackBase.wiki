### Create a Table

```objective-c
+(void)createStackBaseTableWithName:(NSString *)name columns:(NSArray<StackBaseColumn *> *)columns withCompletionBlock:(StackBaseTableCompletion) compBlock;
```

After you have executed the method ```createStackBaseTableWithName:``` for the first time and created TestTable, further calls of the method will connect to the existing TestTable found in your database rather than overwriting it with a new one. While this means that you can run this method whenever you wish to connect to your tables, there is a quicker connection method for tables you already know exist on your database:

### Connect to a Table

```objective-c
+(void)connectToStackBaseTableWithName:(NSString *)name withCompletionBlock:(StackBaseTableCompletion) compBlock;
```