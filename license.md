### 1.第三方登录 , 首先去mob官网下载简约版的SDK#
### 2.导入相对应的库 

    /**  
     导入库  
     libicucore.dylib  
     libz1.2.5.dylib  
     libstdc++.dylib  
     JavaScriptCore.framework  
    */  
### 3.在Appdelegate中加入以下demo

<code>
   [ShareSDK registerApp:@"8f0a05e74b10"
          activePlatforms:@[@(SSDKPlatformTypeSinaWeibo),@(SSDKPlatformTypeWechat),@(SSDKPlatformTypeQQ),]
                 onImport:nil
          onConfiguration:^(SSDKPlatformType platformType, NSMutableDictionary *appInfo) {
              
              switch (platformType)
              {
                  case SSDKPlatformTypeSinaWeibo:
                      //设置新浪微博应用信息,其中authType设置为使用SSO＋Web形式授权
                      [appInfo SSDKSetupSinaWeiboByAppKey:@"589153281"
                                                appSecret:@"a041260319ceb3c26112a1330379b668"
                                              redirectUri:@"http://www.baidu.com"
                                                 authType:SSDKAuthTypeWeb];
                      break;
                      
                  case SSDKPlatformTypeWechat:
                      //设置微信应用信息,其中authType设置为使用SSO＋Web形式授权
                      [appInfo SSDKSetupWeChatByAppId:@"your appid"
                                            appSecret:@"your secret"];
                      break;
                  case SSDKPlatformTypeQQ:
                      //设置QQ应用信息,其中authType设置为使用SSO＋Web形式授权
                      [appInfo SSDKSetupQQByAppId:@"your appid"
                                           appKey:@"your appkey"
                                         authType:SSDKAuthTypeBoth];
                      break;
                  default:
                      break;
              }
              
          }];

</code>
