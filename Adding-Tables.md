### Create A Table

```objective-c
+(void)createStackBaseTableWithName:(NSString *)name columns:(NSArray<StackBaseColumn *> *)columns withCompletionBlock:(StackBaseTableCompletion) compBlock;
```

### Connect to a Table

```objective-c
/*!
 * @brief Connects to a table that already exists in your MySQL database 
 * @discussion The preferred method of connecting to your MySQL database within the StackBase framework. 
This method will retrieve all necessary info from the table in your MySQL database that you have requested and construct an instance of MySQLTable from this data. 
The instance is returned in the completion block.
 * @param name the name of the table you wish to create
 */
+(void)connectToStackBaseTableWithName:(NSString *)name withCompletionBlock:(StackBaseTableCompletion) compBlock;
```