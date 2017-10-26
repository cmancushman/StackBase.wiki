### Add a Row

**Declaration**
```objective-c
-(void)addRows:(NSArray<NSDictionary *> *)rows completionBlock:(StackBaseEditCompletion) compBlock;
```

**Example**
```objective-c
[weakSelf.table addRows:@[@{@"Name" : @"Chris", @"Memo" : @"Checking in for the first time."}, @{@"Name" : @"Sean"}] 
completionBlock:^(BOOL success, NSString *responseMessage) {

    if(success){

        NSLog(@"Operation Successful");

    }else{

        NSLog(@"Operation Unsuccessful: %@", responseMessage);

    }

}];
```