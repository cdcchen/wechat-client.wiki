# wechat-client 使用文档

## [1.x 使用文档](./1.x 使用文档)

## 2.x 安装使用

使用composer安装

```
composer require cdcchen/wechat-client:^2.0.0
```

### 第一步

获取access token

```
use cdcchen\wechat\qy\TokenClient;
$token = TokenClient::getDefaultToken($corpId, $secret);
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
use cdcchen\net\curl\HttpResponse;
use cdcchen\wechat\qy\contact\UserInfoRequest;
use cdcchen\wechat\qy\DefaultClient;

$accessToken = 'xxxxxx';
$client = new DefaultClient($accessToken);
$request = (new UserInfoRequest())->setUserId('user_id');
$data = $client->sendRequest($request, function (HttpResponse $response) {
    return $response->getData();
});
```

其它request使用方法相同。