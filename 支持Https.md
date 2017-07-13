# 支持Https
快速支持Https

# addSSLSocketFactory
`novate.addSSLSocketFactory(getSSLSocketFactory(context,"myssl.cer"))`

或者：

# addSSL

```
int[] certificates = {R.raw.myssl1, R.raw.myssl2,......}
int[] hosts = {"https:// you hosturl2", "https:// you hosturl2",......}  

novate.addSSL(hosts,  certificates)
```

`certificates`是你的ssl证书文件在raw文件下的的id数组，项目中请放到raw资源文件下, `myssl.cer`是证书文件