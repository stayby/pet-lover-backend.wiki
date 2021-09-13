Welcome to the pet-lover-backend wiki!

# 用户管理

path: `/user`

### 获取用户信息

get: `/` // 获取所有用户

get: `/:id`

### 删除

delete: `/:id`

### 注册

post: `/register`

_电话和邮箱必须要有一个_

params: `{
 phone?: number,
 email?: email,
 password: string,
 code: string // 短信验证码或者邮箱验证码
}`

### 更新

put : `/:id`

params: `{
    "nickname": string,
    "email": email,
    "profile": {
        "gender": "male | female",
        "date_of_birth": "YYYY-MM-DD",
        "hobby": string,
        "intreduction": string
    },
    "real_info" : {
        "married_status": "已婚 | 未婚",
        "address": string,
        "company": string,
        "duty": string,
        "monthly_income": string,
        "monthly_budget: string,
        "animal_source", string,
        "hight_spending": string,
        "introduction_for_salvor": string
    }
}`




