因为`FFDB`本身就是设计成对象关系型数据库，下面的内容都是基于`FFStore`的类写的参考代码
```
@interface FFStore : NSObject
/** 店铺名字 **/
@property(nonatomic,copy) NSString *name;
/** 店员总数 **/
@property(nonatomic,assign) NSInteger memberCount;
/** 店铺说明 **/
@property(nonatomic,copy) NSString *desc;
/** 店铺地址 **/
@property(nonatomic,copy) NSString *address;
@end
```
1. 增  
此时店铺表里没有任何商店，我们去给他插入几条数据
```
FFStore *aStore = [[FFStore alloc]init];
aStore.name = @"商店A";
FFStore *bStore = [[FFStore alloc]init];
FFStore *cStore = [[FFStore alloc]init];
[aStore insertObject];
[bStore insertObject];
[cStore insertObject];
```
在调用`insertObject`的方法的时候，会将`FFStore`所有属性都插入到表中，属性值为`nil`的会被转成空字符串@""

2. 删

3. 改
4. 查