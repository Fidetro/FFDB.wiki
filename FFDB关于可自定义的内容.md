关于可自定义的内容都在`FFDataBaseModel+Custom`类中  
还是用这个类做演示
```
@interface FFStore : NSObject
/** 店铺名字 **/
@property(nonatomic,copy) NSString *name;
/** 店员总数 **/
@property(nonatomic,assign) NSInteger memberCount;
/** 商店说明 **/
@property(nonatomic,copy) NSString *desc;
/** 商店别名（额外的属性，不需要存储到数据库中） **/
@property(nonatomic,copy) NSString *nickname;
@end
```
很多情况下，ORM模型会直接拿到去处理逻辑，但是有可能需要增加额外的属性，但是不需要存储到数据库中，这时候就需要在对应的ORM模型类中重写`+ (NSArray *)memoryPropertys`方法
```
@implementation FFStore
 + (NSArray *)memoryPropertys
 {
    return @[@"nickname"];//假设我们不需要nickname这个字段
 }
@end

```
FFDB所有的字段属性都是默认`TEXT`,如果你有需要修改字段
```


/**
 If you want custom columnType you need overwirte in subclass ,like:
 + (NSDictionary *)columnsType
 {
    return @{@"property":@"columnType"};
 }
 */
+ (NSDictionary *)columnsType;

/**
 If you want custom column you need overwirte in subclass ,like:
 
 + (NSDictionary *)customColumns
 {
 return @{@"d":@"dog"};
 }
 */
+ (NSDictionary *)customColumns;


+ (NSString *)tableName;
```