# aliddns

#!/bin/bash
set -e

###########  用户需要填写的 5 个变量  ###########
ACCESS_KEY_ID="LTAI***"
ACCESS_KEY_SECRET="KhKm***"
DOMAIN="www@example.com"   # 例如  "www@example.com" 或 "@example.com"
MY_IP=""                 # 留空则自动获取 IPv4；若手动填写则直接用它
USE_IPV6=0               # 0=IPv4(A记录)  1=IPv6(AAAA记录)
#################################################

CURL_SSL="curl"
CURL="$CURL_SSL"
DATFILE="/opt/duckdns/aliyun_ddns.dat"
ERRFILE="/opt/duckdns/aliyun_ddns.err"
