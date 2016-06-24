## 相关Client

- `cdcchen\wechat\qy\ServerClient`


## 实例化Client

```php
$client = new ServerClient($accessToken);
```


## 获取设备及用户信息

**Request**

```php
cdcchen\wechat\qy\CallbackServerIPRequest
```

**Client**

```php
$data = $client->getCallbackIP();
```
