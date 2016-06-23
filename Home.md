# wechat-client 使用文档

[1.x 使用文档](./1.x 使用文档)

#

### 第一步

获取access token

```
$token = \cdcchen\wechat\qy\AccessToken::fetch($corp_id, $corp_secret);
```

返回的`$token`是一个数组：

```
$token = [
    "access_token" => "1zdPa4XiLHLWghSf2FgpmmIs5t-6xewtSMru-pYOvFIWv-gBHEMYeKM7dRsH-ocv",
    "expires_in" => 7200
]
```

### 第二步

```
$accessToken = 'xxxxxx';
$client = new \cdcchen\wechat\qy\ServerClient($accessToken);
$data = $client->getCallbackIP();
```

其它client使用方法相同。