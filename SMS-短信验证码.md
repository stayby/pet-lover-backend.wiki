path: `/sms`

### 获取验证码

post: `/`

params: 
```
{
  phone: string
}
```


### 校验验证码

post `/verily`

params: 
```
{
  phone: string,
  code: string
}
```
