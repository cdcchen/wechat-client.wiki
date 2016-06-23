# wechat-client 使用文档

## [1.x 使用文档](./1.x 使用文档)

## 2.x 安装使用

使用composer安装

```shell
composer require cdcchen/wechat-client:^2.0.0
```

## 基本使用方法

### 第一步

获取access token

```php
try {
    use cdcchen\wechat\qy\TokenClient;
    $token = TokenClient::getDefaultToken($corpId, $secret);
} catch (RequestException $e) {
    // 所有请求返回的http status 值等于200的都会抛出此异常
} catch (ResponseException $e) {
    // 所有返回错误信息的请求都会抛出此异常
}
catch (\Exception $e) {
    // 未知异常
}
```

返回的`$token`是一个数组：

```php
$token = [
    "access_token" => "1zdPa4XiLHLWghSf2FgpmmIs5t-6xewtSMru-pYOvFIWv-gBHEMYeKM7dRsH-ocv",
    "expires_in" => 7200
]
```

### 第二步

使用具体的接口，以获取一个用户的信息为例：

```php
use cdcchen\net\curl\HttpResponse;
use cdcchen\wechat\qy\contact\UserInfoRequest;
use cdcchen\wechat\qy\DefaultClient;

$accessToken = 'xxxxxx';
$client = new DefaultClient($accessToken);
$request = (new UserInfoRequest())->setUserId('user_id');
try {
    $data = $client->sendRequest($request, function (HttpResponse $response) {
        return $response->getData();
    });
} catch (RequestException $e) {
    // 所有请求返回的http status 值等于200的都会抛出此异常
} catch (ResponseException $e) {
    // 所有返回错误信息的请求都会抛出此异常
}
catch (\Exception $e) {
    // 未知异常
}
```

其它request使用方法相同。


## 内建快捷Client使用方法

以获取一个用户的信息为例：


```php
use cdcchen\wechat\qy\UserClient;

$client = new UserClient($accessToken);
try {
    $data = $client->getInfo('user_id');
} catch (RequestException $e) {
    // 所有请求返回的http status 值等于200的都会抛出此异常
} catch (ResponseException $e) {
    // 所有返回错误信息的请求都会抛出此异常
}
catch (\Exception $e) {
    // 未知异常
}
```


## 所有接口对应的`Request`和`Client`列表

- [身份验证接口](身份验证接口)
- [应用管理接口](应用管理接口)
- [部门管理接口](部门管理接口)
- [用户管理接口](用户管理接口)
- [标签管理接口](标签管理接口)
- [素材管理接口](素材管理接口)
- [自定义菜单管理接口](自定义菜单管理接口)
- [发消息接口](发消息接口)
- [会话服务接口](会话服务接口)
- [单点登录接口](单点登录接口)
- [套件管理接口](套件管理接口)
- [摇一摇周边接口](摇一摇周边接口)
- [获取微信服务器的ip段接口](获取微信服务器的ip段接口)