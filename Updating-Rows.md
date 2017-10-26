### Rows and Conditions

When querying for rows, StackBaseCondition objects are often used to help refine results. To understand these better, [take a look at the docs for StackBaseCondition.](https://github.com/cmancushman/StackBase/wiki/Basic-Conditions)

***

### Update Rows That Satisfy a StackBaseCondition

**Declaration**
```objective-c
-(void)updateRowsThatSatisfyTheCondition:(StackBaseCondition *)condition withFieldsAndValues:(NSDictionary *)fieldsAndValues completionBlock:(StackBaseEditCompletion) compBlock;
```

**Example**
```objective-c
[weakSelf.table updateRowsThatSatisfyTheCondition:[StackBaseCondition columnWithName:@"Name" isEqualTo:@"Sean"] 
withFieldsAndValues:@{@"Memo" : @"Hey Chris! This is my first memo. Am I doing this right?"} 
completionBlock:^(BOOL success, NSString *responseMessage) {

    if(success){

        NSLog(@"Update Successful.");

    }else{

        NSLog(@"Update Unsuccessful: %@", responseMessage);

    }

}];
```

**Note** <br>
- When passing numeric values as objects to be added in a row (@"example_numeric_field" : @4), the numbers must be formatted as NSNumbers or be prefixed with '@' in order to be processed by the backend.