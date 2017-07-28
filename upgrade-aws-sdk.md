# Upgrade AWS SDK
> 需要把图片上传到AWS的S3里面，使用了paperclip

    gem 'paperclip'
    gem 'aws-sdk', '< 2.0'

> 由于需要使用sns认证的功能，AWS需要升级到2.x版本，直接修改掉Gemfile中aws-sdk的版本

    gem 'aws-sdk', '~> 2.3.0'

> 本地测试上传图片功能没有影响，上传到服务器后出现以下错误

    uninitialized constant Paperclip::Storage::S3::AWS

> 调查发现本地还有aws 1.x版本的gem包，所以没有出现以上问题；
把aws所有版本都的gem包都卸载掉在执行bundle install后可以重现这个问题。
再次阅读了paperclip的readme和releases，发现5.0版本才支持2.x版本的aws-sdk;
所以需要把paperclip也要升级到5.0，修改后的Gemfile

    gem 'paperclip', '~> 5.0.0'
    gem 'aws-sdk', '~> 2.3.0'

> 查看了release note, 还需要添加了 s3_region 的配置

    With aws-sdk v2, S3 storage requires you to set the s3_region.
    s3_region may be nested in s3_credentials, and (if not nested in
    s3_credentials) it may be a Proc.

> 配置完以后测试成功。使用paperclip上传附件到s3可以参考一下链接。

https://devcenter.heroku.com/articles/paperclip-s3