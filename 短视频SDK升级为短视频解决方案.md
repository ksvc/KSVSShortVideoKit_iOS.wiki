
## 1 Token申请
短视频解决方案需要进行新的鉴权，在鉴权时需要进行Token的申请。申请步骤如下：
 1. 若购买短视频解决方案套餐包，需进入[金山云短视频解决方案官网](https://www.ksyun.com/post/solution/KSVS)，点击“购买套餐包”，确认购买，填写表单信息，授权token会以邮件的形式提供。
 2. 若单独购买短视频SDK，联系金山云销售进行授权申请，或者直接拨打：62927777 转 5120
 
## 2 依赖
* 去掉原来的依赖以及相关代码，包括本地导入的短视频代码

```    
    pod 'KSYMediaEditorKit'
```
* 新增依赖

```
   pod 'KSVSShortVideoKit_iOS', '~>1.1.0'
```
## 4 替换鉴权逻辑
* [原有鉴权流程(点击查看具体的WIKI文档)](https://github.com/ksvc/KSYMediaEditorKit_iOS/wiki/offlinesdkauth)
 
在原来使用短视频SDK时，需要购买短视频SDK的token并且调用短视频SDK的鉴权代码进行鉴权。
```
/**
 @abstract 短视频SDK鉴权函数
 
 @param token 联系商务获取
 @param complete 鉴权结果
 */
+ (void)sendClipSDKAuthRequestWithToken:(NSString *)token
                               complete:(void (^)(KSYStatusCode rc, NSError *error))complete;
```
在替换新的SDK后，这一块需要调用短视频解决鉴权流程。当短视频解决方案鉴权完成后，您不需要在使用短视频SDK、KS3上传等等的鉴权流程。

请查看demo代码，使用新的鉴权逻辑代码，删除原有短视频SDK、KS3上传等等的鉴权流程。
```
/**
 * @abstract 鉴权接口
 * @param bundleIdentifier App包名
 * @param ksvsToken KSVSDk鉴权所需的token(由金山云颁发)
 * @param accessToken App Server下发的token(登录App后，由App Server后返回的token，可参考KSVSDemo部分)
 * @param success 请求鉴权信息成功后的回调
 * @param failure 请求鉴权信息失败后的回调（KSVSError错误码参考KSVSErrorCodeDefines.h）
 */
+ (void)authWithBundleIdentifier:(NSString *)bundleIdentifier
                       ksvsToken:(NSString *)ksvsToken
                     accessToken:(NSString *)accessToken
                         success:(void(^)(void))success
                         failure:(void(^)(KSVSError *ksvsError))failure;

调用示例：
[KSVSAuthService authWithBundleIdentifier:bundleId ksvsToken:ksvsToken accessToken:kCurrUser.token success:^{
     // 在这里执行鉴权成功后的操作
} failure:^(KSVSError *ksvsError) {
    // 在这里查看鉴权出错的信息
}];
```

