# CMS@TIFR
Welcome to the CMS-TIFR wiki!

### Setup Persistent Proxy at UI or lxplus
Add to .bashrc
```
# need to have .proxy folder at ~/
export _PROXYPATH=/home/athachay/.proxy/x509up_u56621
alias doproxy='voms-proxy-init --valid 12:00 --voms cms ; setProxyFromTmp'
alias doproxy48="voms-proxy-init --voms cms --valid 48:00; setProxyFromTmp"
alias doproxy196="voms-proxy-init --voms cms --valid 196:00; setProxyFromTmp"
export X509_USER_PROXY=$_PROXYPATH

