
```
const PetLiveStatus = {
  field: '流浪中（群护/放归）',
  waite_for_adopte: '待领养',
  adopted: '已领养',
  family: '家养猫',
  missing: '走失中'
}

```

### 获取宠物列表

get: `/pet`

query: 
```
{
   user_id: number // 获取owner 是这个id 的动物
}
```

### 获取宠物信息

public get: `/pet/{id}`


### 新增一个宠物

post: `/pet?user_id={id}`

```
{
    "nickname": string,
    "gender": "male | femal",
    "date_of_birth": "yyyy-mm-dd",
    "category": "cat | dog | other",
    "origin": "family | field",
    "live_status": one of Object.keys(PetLiveStatus),
    "salvor_id": number,
    "adopter_id": number,
    "owner_id": number, // 可选，根据领养状态修改
    "introduction": tring,
    "details": string
}
```


### 修改动物信息

put: `/pet/{id}?user_id={id}`

```
{
    "nickname": string,
    "gender": "male | femal",
    "date_of_birth": "yyyy-mm-dd",
    "category": "cat | dog | other",
    "origin": "family | field",
    "live_status": one of Object.keys(PetLiveStatus),
    "salvor_id": number,
    "adopter_id": number,
    "owner_id": number, // 可选，根据领养状态修改
    "introduction": tring,
    "details": string
}
```


### 删除动物


delete: `/pet/{id}?user_id={user_id}`

### 上传照片

post `/pet/:id/album`


## 宠物标签

```
{
  name: string,
  category:  string
}
```

### 保存新标签

post： `/pet/tag`


### 修改

post: `/pet/tag/:id`


### 删除标签

delete: `/pet/tag/:id`


### 获取列表

get: `/pet/tags`


