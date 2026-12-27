# YunTowerAccount-NodeSDK

云塔开放认证平台官方Node SDK   

- 官网：[https://account.yuntower.com](https://account.yuntower.com)   
- 文档：[https://docs.yuntower.com/account/open.html](https://docs.yuntower.com/account/open.html)
- NPM：[https://www.npmjs.com/package/@yuntower/yuntower-account-node-sdk](https://www.npmjs.com/package/@yuntower/yuntower-account-node-sdk)


```
npm i @yuntower/yuntower-account-node-sdk   
```

Provide by YunTower

### 兑换重定向授权码

发起授权时使用 `redirect_url` 的场景，兑换时传入相同的原始地址：

```ts
const token = await sdk.getUserToken(code, {
  redirectUri: 'http://localhost:5173/user/login',
});
```

地址不包含授权完成后追加的 `code`、`state` 等参数。
