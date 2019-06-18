### 构造方法

> new \mon\captcha\Captcha(array $config = []);

##### 参数

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| config| 否 | array | 自定义配置信息 |

### 创建验证码

> $captcha->create(string $id = '')

##### 参数

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| id | 否 | string | 验证码标识位，用于同页面多个验证码区分 |

##### 响应

存在 FApi/Response 对象的情况下返回 FApi/Response 对象，否则无返回值，直接输出图像验证码，返回验证码信息

##### DEMO

```php

$code = (new \mon\captcha\Captcha())->create();
file_put_contents('t.log', var_export($code, true));

```

### 校验验证码，需要SESSION支持

> $captcha->check(string $code, string $id = '')

##### 参数

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| code | 是 | string | 验证码信息 |
| id | 否 | string | 验证码标识位，用于同页面多个验证码区分 |

##### 响应

返回布尔值表示成功失败

##### DEMO

```php

$captcha = new \mon\captcha\Captcha();
$check = $captcha->check('1234');
var_dump($check);

```

### 获取验证码

> $captcha->getCode(string $id = '')

##### 参数

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| id | 否 | string | 验证码标识位，用于同页面多个验证码区分 |

##### 响应

返回验证码信息

##### DEMO

```php

$captcha = new \mon\captcha\Captcha();
$captcha->create();
$code = $captcha->getCode();
file_put_contents('t.log', var_export($code, true));

```

### 删除验证码

> $captcha->delCode(string $id = '')

##### 参数

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
| id | 否 | string | 验证码标识位，用于同页面多个验证码区分 |

##### 响应

无

##### DEMO

```php

$captcha = new \mon\captcha\Captcha();
$captcha->delCode();

```



