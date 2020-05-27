02对接SSPanel UIM完整教程
sprov编辑了此页面 14小时前 · 5个修订
一键安装＆更新
bash <(curl -Ls https://blog.sprov.xyz/soga.sh)
或者，两个都可以

bash <(curl -Ls https://raw.githubusercontent.com/sprov065/soga/master/install.sh)
初步，配置soga
第一次安装完成后，编辑配置文件，配置文件位置在/etc/soga/soga.conf

type=sspanel-uim                             # 目前支持 sspanel-uim，其它面板以后更新支持
api=webapi                                   # 目前支持 webapi 对接，数据库对接以后更新支持
webapi_url=https://xxx.com/                  # webapi url，填写面板主页地址
webapi_mukey=xxxx                            # webapi key
node_id=1                                    # 节点id
soga_key=                                    # 授权key，社区版无需填写，最多支持88用户，商业版无限制
cert_file=                                   # 证书公钥文件路径，以后更新支持自动申请证书，若未开启tls则无需填写
key_file=                                    # 证书密钥文件路径，以后更新支持自动申请证书，若未开启tls则无需填写
user_conn_limit=0                            # 限制用户IP数，0代表无限制，默认会优先使用面板设置的限制IP数，在部分旧版面板下可能会获取不到，则使用这个值
第二步，配置前端节点地址
假设有域名hk.domain.com，根据特定示例开启或未开启CDN，服务器IP为1.3.5.7
path参数需以/开头
server参数是显示给用户连接的地址，在开启CDN的情况下一定要填CDN域名，否则将无法使用CDN
NAT时使用inside_port，inside_port表示互连内部监听的端口，当NAT商家提供给您的外部端口和您服务器监听的内部端口交替时使用
官方地址格式：

IP;用户连接的端口; alterId;（tcp或ws）;（tls或不填）; path = / xxx | host = xxxx.com | server = xxx.com | inside_port = xxx

tcp示例，请注意tcp后面有两个分号

ip; 12345; 2; tcp ;; server =域名

示例：1.3.5.7; 12345; 2; tcp ;; server = hk.domain.com

tcp + tls示例

ip; 12345; 2; tcp; tls; server =域名| host =域名

示例：1.3.5.7; 12345; 2; tcp; tls; server = hk.domain.com | host = hk.domain.com

ws示例，若不用CDN，可以去掉host

ip; 80; 2; ws ;; path = / xxx | server =域名| host = CDN域名

示例：1.3.5.7; 80; 2; ws ;; path = / v2ray | server = hk.domain.com | host = hk.domain.com

ws + tls示例，如果不用CDN，可以去掉host

ip; 443; 2; ws; tls; path = / xxx | server =域名| host = CDN域名

示例：1.3.5.7; 443; 2; ws; tls; path = / v2ray | server = hk.domain.com | host = hk.domain.com

纳特机

ip; NAT外部端口; 2; ws ;;路径= / xxx |服务器=域名|主机= CDN域名| inside_port = NAT内部端口

示例：1.3.5.7; 34567; 2; ws ;; path = / v2ray | server = hk.domain.com | host = hk.domain.com | inside_port = 34567

nat机ws + tls，大部分商家不支持80和443访问，所以不能用CDN

ip; NAT外部端口; 2; ws; tls; path = / xxx | server =域名| host =域名| inside_port = NAT内部端口

示例：1.3.5.7; 34567; 2; ws; tls; path = / v2ray | server = hk.domain.com | host = hk.domain.com | inside_port = 34567

nat机tcp模式也是同理，这里不再模仿。

第三步，启动soga
soga start
若出现启动失败的情况，使用soga status查看错误信息