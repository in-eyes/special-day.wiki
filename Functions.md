## 云函数

### \# createSpDay 创建日子（ok）

**request**

*⚠️：name 和 date 必填，否则返回 4000*

```javascript
{
  name: "脱单纪念日",
  notes: "备注",
  bg: "#333333",
  date: "2019-06-09",
  dateType: "solar | lunar",
  cycleType: "year | month | none",
  active: true,
  status: 1,
  law: false
}
```

**return**

```javascript
{
  code: 2000,
  msg: '创建成功'
}
```

### \# updateSpDay 更新日子

**request**

*⚠️：这里需要传 _id，在获取日子的接口会返回的*

```javascript
{
  _id: "XLOIWEUROIMSVNOIWER",
  name: "脱单纪念日",
  notes: "备注",
  bg: "#333333",
  date: "2019-06-09",
  dateType: "solar | lunar",
  cycleType: "year | month | none",
  active: true,
  status: 1
}
```

**return**

```javascript
{
  code: 2000,
  msg: '更新成功'
}
```

### \# getSpDay 获取单个日子

**request**

```javascript
{
  _id: "XLOIWEUROIMSVNOIWER"
}
```

**return**

```javascript
{
  code: 2000,
  msg: "成功",
  data: {
    _id: "XLOIWEUROIMSVNOIWER",
    openId: "XLKJFLJWOEIRU",
    name: "脱单纪念日",
    notes: "备注",
    bg: "#333333",
    date: "2019-06-09",
    dateType: "solar | lunar",
    cycleType: "year | month | none",
    active: true,
    status: 1,
    law: false,
    dayCount: 10,
    createTime: new Date(),
    updateTime: new Date()
  }
}
```

### \# getSpDayList 获取日子列表

**request**

```javascript
{}
```

**return**

```javascript
{
  code: 2000,
  msg: "成功",
  data: [
    {
      _id: "XLOIWEUROIMSVNOIWER",
      openId: "XLKJFLJWOEIRU",
      name: "脱单纪念日1",
      notes: "备注",
      bg: "#333333",
      date: "2019-06-09",
      dateType: "solar | lunar",
      cycleType: "year | month | none",
      active: true,
      status: 1,
      law: false,
      dayCount: 10,
      createTime: new Date(),
      updateTime: new Date()
    },
    {
      _id: "XLOIWEUROIMSVNOIWER",
      openId: "XLKJFLJWOEIRU",
      name: "脱单纪念日2",
      notes: "备注",
      bg: "#333333",
      date: "2019-06-09",
      dateType: "solar | lunar",
      cycleType: "year | month | none",
      active: true,
      status: 1,
      law: false,
      dayCount: 10,
      createTime: new Date(),
      updateTime: new Date()
    }
  ]
}
```

### \# deleteSpDay 删除日子

**request**

```javascript
{
  _id: "XLOIWEUROIMSVNOIWER"
}
```

**return**

```javascript
{
  code: 2000,
  msg: '删除成功'
}
```

## 例子

```javascript
async testCloudFunction () {
  const { result } = await wx.cloud.callFunction({
    name: 'getOpenId',
    data: {
      _id: 'XLOIWEUROIMSVNOIWER'
    }
  });
  console.log(result);
}
```

- name 就是云函数的名字，区分大小写
- data 对象里面传参数
- result 是一个对象，结构如下

```javascript
{
  code: 2000,
  msg: '删除成功'
}
```

具体使用参考 https://developers.weixin.qq.com/miniprogram/dev/wxcloud/reference-client-api/functions/callFunction.html

## 错误码

```
2000: 成功
4000: 参数错误
5000: 失败或系统错误
```

