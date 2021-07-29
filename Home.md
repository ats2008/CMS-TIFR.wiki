# CMS@TIFR
Welcome to the CMS-TIFR wiki!

### Setup Persistent Proxy at UI or lxplus
Add to .bashrc
```
# need to have .proxy folder at ~/
export _PROXYPATH=/home/athachay/.proxy/x509up_u56621
alias doproxy='voms-proxy-init --valid 12:00 --voms cms ;'
alias doproxy48="voms-proxy-init --voms cms --valid 48:00;"
alias doproxy196="voms-proxy-init --voms cms --valid 196:00;"
export X509_USER_PROXY=$_PROXYPATH

