# 支持Https

# addSSLSocketFactory
`novate.addSSLSocketFactory(getSSLSocketFactory(context,"file.cer"))`

或者：

# addSSL
int[] certificates = {R.raw.myssl1, R.raw.myssl2,......}
int[] hosts = {"https:// you hosturl2", "https:// you hosturl2",......}  
novate.addSSL(hosts,  certificates)
   