# 2.1.4补丁和系统配置清单

1.   **TB全局配置文件**
    
    登录172.16.62.246服务器查看
    
    **配置文件位置在/teambition/app/helm/values.prod.yaml**
    
    ```javascript
    ---
    ###################################################################
    ################ 该配置文件中的所有变量都可以在服务中使用 ###############
    #node节点调度
    nodeSelector:
      "kubernetes.io/role": "node"
    replicas: 2      #节点服务起2个
    ###################################################################
    K8S_TYPE: TES # TES, aliyun
    K8S_NAMSPACE: default    #命名空间
    K8S_IMAGE_SECRET:  #非TES部署客户端请修改为私有仓库秘钥,比如teambition-registry-private-secret
    IMAGE_REGISTRY: registry.teambition.net #非TES部署客户端请修改为私有镜像仓库地址
    IMAGE_REGISTRY_USER: fake      #默认值不需要动
    IMAGE_REGISTRY_PASSWORD: fake
    admin_emails: oLPYTXiZaTyI@teambition.email.com,test@test.com  #授权谁可以使用cms管理平台，访问方式IP/cms
    
    ###################################################################
    # 判断集群是否为单机集群。如果为单机，手动修改下列值为true
    ###################################################################
    is_single_cluster: false
    ###################################################################
    # Teambition 域名配置
    ###################################################################
    TEAMBITION_DOMAIN: 172.16.61.50     #主域名
    TEAMBITION_PORT: 80   # 443/80/其他端口，建议用443/80
    TEAMBITION_FILE_DOMAIN: 172.16.61.50   #文件域名
    TEAMBITION_FILE_PORT: 4443
    TEAMBITION_SESSION: 172.16.61.50    #固定值
    TEAMBITION_INTERNAL_DOMAIN: "urbs-internal"  # urbs-internal 一般为固定值，不需要改
    
    ###################################################################
    # 其他 IPADDR 一般写master1的ip
    ###################################################################
    IPADDR: 172.16.62.246
    https: http    #是否启用ssl
    IS_SSL: false
    
    HTTP_PROXY_HOST:  #默认值
    HTTP_PROXY_PORT:
    HTTP_NO_PROXY: tbs-tcmo,dingtalk,tbs-user,tbs-authbase,tbs-core,tbs-org,tbcore,aesi,tcs,boards,urbs-internal,master1.teambition.local,master2.teambition.local,master3.teambition.local,10.0.0.0/24
    
    ###################################################################
    # 多域名配置
    # MULTI_DOMAINS 可以配置多个,多域名配置参考: https://alidocs.dingtalk.com/i/nodes/ZgpG2NdyVXRmQ0jgCD5popDQ8MwvDqPk
    # host 配置如果是 80 或者 443 的不要带上端口, 例如 tb.a.com, 而不是 tb.a.com:80
    # MULTI_DOMAI_FORWARDED_HOST 默认为 TB-Host
    ###################################################################
    MULTI_DOMAINS_ENABLED: false
    MULTI_DOMAI_FORWARDED_HOST: TB-Host
    MULTI_DOMAI_MONITORING_TYPTES:
      - "text/css"
      - "text/csv"
      - "text/html"
      - "text/javascript"
      - "application/json"
      - "text/plain"
      - "application/xhtml+xml"
      - "application/xml"
      - "*/*"
    MULTI_DOMAI_MONITORING_METHODS:
      - GET
      - POST
      - PUT
      - PATCH
      - DELETE
      - OPTIONS
    MULTI_DOMAINS:
    # 以下是一个示例配置
    #  - host: qiaomin.knative.teambition.net
    #    schema: http
    #    cookieDomain: .knative.teambition.net
    #    fileSchema: http
    #    fileHost: qiaomin-file.knative.teambition.net
    
    ###################################################################
    # 文件系统
    ###################################################################
    MINIO_USERNAME: minioadmin  #账号
    MINIO_PASSWORD: RkzaOG22eW  #密码
    MINIO_BUCKET_NAME: "teambition-file"     #桶名字
    MINIO_WRONG_BUCKET_NAME: "teambition-file-test"
    MINIO_GATEWAY_ENABLED: false # 是否将 minio 作为代理使用，目前将 minio 作为 oss、s3、nas 的代理
    MINIO_GATEWAY_TYPE: s3 # minio 代理类型，可选值 s3 | nas
    MINIO_GATEWAY_ENDPOINT: "https://oss-cn-zhangjiakou.aliyuncs.com/"
    MINIO_SKIP_MIGRATE_JOB: false
    MINIO_SKIP_CREATE_BUCKET_JOB: false
    # 使用客户提供的 PV
    MINIO_PV_VOLUME_NAME:
    # PV使用的sc
    MINIO_PV_STORAGE_CLASS_NAME:
    
    OSS_ENABLED: false # 开启后使用 oss 代替 minio 作为文件系统
    OSS_ENDPOINT: oss-cn-zhangjiakou.aliyuncs.com
    # OSS_INTERNAL_ENDPOINT: oss-cn-zhangjiakou-internal.aliyuncs.com # 同地域 ecs 建议开启
    # OSS_ACCELERATE_ENDPOINT: oss-accelerate.aliyuncs.com # 海外加速地址（可选）
    OSS_AK: fakeOssAk
    OSS_SK: fakeOssSK
    OSS_BUCKET: teambition-file-test
    OSS_REGION: oss-cn-zhangjiakou
    OSS_ROLEARN: fakeOssArn
    
    IMM_ENABLED: false # 私有部署 imm 预览开关
    IMM_ENDPOINT: http://imm.cn-zhangjiakou.aliyuncs.com
    IMM_AK: fakeOssAk
    IMM_SK: fakeOssSK
    IMM_PROJECT: teambition-file-test-imm
    IMM_ROLEARN: fakeOssArn
    
    ###################################################################
    # mongodb 配置
    # MONGODB_ADDR: {{ MONGODB_ADDR }} # 类似 '10.24.38.44:27017','10.24.38.45:27017','10.24.38.46:27017'
    # MONGODB_USERNAME: {{ MONGODB_USERNAME }}  # 可读可写账号，默认root
    # MONGODB_OPTS: rs0  #replica 名称，默认rs0
    # MONGODB_OPTS_STR: rs0 # 类似：authsource=admin&replicaset=rs0
    ###################################################################
    MONGODB_PASSWORD: SBtRRwQHRmd8u9EHm_I3uYptOH1aXg      #登录密码
    # ['10.24.38.44:27017','10.24.38.45:27017','10.24.38.46:27017']
    MONGODB_ADDRS: ['172.16.62.246:27017','172.16.62.175:27017','172.16.62.174:27017']
    MONGODB_ADDR: 172.16.62.246:27017,172.16.62.175:27017,172.16.62.174:27017
    MONGODB_USERNAME: root   #root用户
    MONGODB_OPTS: rs0
    #MONGODB_OPTS_STR：replicaSet模式：authSource=admin&replicaSet=rs0；非replicaSet模式，直连的话加上directConnection=true,比如authSource=admin&directConnection=true
    MONGODB_OPTS_STR: authSource=admin&replicaSet=rs0  #默认replicaSet模式
    #MONGODB_OPTS_STR2: go应用mongo直连串，replicaSet模式：authSource=admin&replicaSet=rs0；非replicaSet模式，比如authSource=admin&connect=direct
    MONGODB_OPTS_STR2: authSource=admin&replicaSet=rs0  #默认replicaSet模式
    
    ###################################################################
    # mq消息队列 配置
    ###################################################################
    ROCKETMQ_GROUP_PREFIX:
    ROCKETMQ_GROUP_SUFFIX:
    ROCKETMQ_TOPIC_PREFIX:
    ROCKETMQ_TOPIC_SUFFIX:
    ROCKETMQ_NAMESRV1: 172.16.62.246
    ROCKETMQ_PORT: 9876  #端口
    ROCKETMQ_NAMESPACE:
    ROCKETMQ_ACCESS_KEY: fake
    ROCKETMQ_ACCESS_SECRET: fake
    ROCKETMQ_NAMESRV2: 172.16.62.175
    ROCKETMQ_NAMESRV3: 172.16.62.174
    
    # 如果是自建的rocketmq集群，需要配置集群名称
    CLUSTER_NAME: DefaultCluster
    #BROKER_NAME: fake
    
    # 如果是阿里云rocketmq需要配置以下内容
    ENDPOIND:
    
    ###################################################################
    # elasticsearch 配置
    ###################################################################
    ES_PORT: 9205 # 默认 9025
    ELASTIC_USER: elastic    #账号
    ELASTIC_PASSWORD: vVvj71nbZQ4WC5gmgyA2    #密码
    ES_VERSION: 7.x  # 可选6.x， 7.x， 推荐7.x
    ES_HOST1: 172.16.62.246
    ES_HOST2: 172.16.62.175
    ES_HOST3: 172.16.62.174
    # 搜索兼容jieba和ik两种中文插件，默认是jieba
    CHINESE_ANALYZER: jieba
    
    ###################################################################
    # redis 配置
    ###################################################################
    REDIS_PORT: 6379 # 一般默认6379
    REDIS_PASSWORD: hlI1pzMejhaX8rHTFX90Xu2A6ZLDB2    #密码
    REDIS_HOST1: 172.16.62.246
    REDIS_HOST2: 172.16.62.175
    REDIS_HOST3: 172.16.62.174
    
    ###################################################################
    # postgrasql 配置
    ###################################################################
    PG_HOST: pgsql-postgresql-ha-pgpool.middleware.svc.cluster.local
    PG_PORT: 5432   #端口
    PG_USER: postgres   #用户
    PG_PASSWORD: docker   #密码
    
    ############################################################################################
    # jdbc-connect的查询方式配置，simple仅用于简单查询
    ############################################################################################
    preferQueryMode_value: simple
    
    ###################################################################
    # kafka 配置
    ###################################################################
    KAFKA_SERVERS: kafka.middleware.svc.cluster.local:9092 #类似 kafka.middleware.svc.cluster.local:9092
    
    ###################################################################
    # zookeeper 配置
    ###################################################################
    ZOOKEEPER_HOST: kafka-zookeeper.middleware #类似 kafka-zookeeper.middleware
    ZOOKEEPER_PORT: 2181    #端口
    
    ###################################################################
    # mysql/mariadb 配置
    ###################################################################
    MYSQL_URL: mariadb-galera.middleware.svc.cluster.local  # 类似 mariadb-galera.middleware.svc.cluster.local
    MYSQL_PORT: 3306    #端口
    MYSQL_PASSWORD: dZQDgk84ZIZKpOoZ   #密码
    MYSQL_USER: root #用户
    
    ############################################################################################
    # 其他特殊配置
    # 如果业务服务需要特殊配置，比如私有部署域名、企业Id等，可以在后面配置，然后在自己的服务中配置同样的变量占位符
    ############################################################################################
    GEELY_PREVIEW_ENABLED: false # 吉利自建预览服务，仅吉利部署时为 true
    
    ############################################################################################
    # account-third 特殊配置
    # 如果环境中有 account-third 登录登录配置诉求，比如将 /login 地址转发到 account-third
    # 下面配置示例 如下 ACCOUNT_THIRD_LOGIN: {{ TEAMBITION_DOMAIN }}/third/login
    # 下面配置示例 如下 ACCOUNT_THIRD_LOGOUT: {{ TEAMBITION_DOMAIN }}/third/logout
    ############################################################################################
    ACCOUNT_THIRD_LOGIN:
    ACCOUNT_THIRD_LOGOUT:
    
    ############################################################################################
    # accounts 特殊配置
    # 私有部署环境中如果用户需要屏蔽弱密码，可以将弱密码配置到如下keys 中，字符串采用全等匹配
    # 例如 ACCOUNT_WEAK_PASSWORDS: ['123!@abc'], 则用户在重置密码的时候如果设置的新密码是 123!@abc 则会
    # 返回 weak.password 错误提醒
    ############################################################################################
    ACCOUNT_WEAK_PASSWORDS: []
    # 是否禁止注册,默认为false
    DISABLE_SIGNUP: true
    DISABLE_PRIVATE_APP_AND_QR_LOGIN: true
    
    ############################################################################################
    # tbweb及light-host 特殊配置
    ############################################################################################
    # DINGTALK_BRIDGE_SERVICE: 'https://test-private-docs.teambition.net/one/tb' 钉钉文档私有部署下一个tb.dingtalk.com的平替服务
    PUBLIC_TEMPLATE_DISABLE: false #是否打开项目模板
    fieldsAreaDirectUploadDisabled: false
    maxUniqueIdLength: 6
    useCopySubTaskNewApi: false
    paginationTable: 100
    tbweb_title: "Teambition · 团队协作工具创导者"  # 页面标题
    tbweb_hideDefaultNotificationApp: false  # 隐藏系统通知的Teambition分组
    tbweb_hideHelpEntry: true  # 针对无法访问外网的场景, 关闭帮助入口
    tbweb_ganttHelpDocUrl: true
    # tbweb_ganttExportCustomLogo: true # 部分企业不希望看到甘特图导出Logo
    tbweb_globalLoading: true # H5应用是否展示开屏Logo
    tbweb_defaultProjectVisibility: project # H5创建项目是默认的可见范围 project | organization
    tbweb_FEATURES_overviewFieldsLimit: 100 # 项目概览字段限制
    tbweb_FEATURES_supportCopyProjectWithPartialDocs: false # for 鼎捷的知识库需求，允许关联的知识库同步项目名称和复制时只复制关联的部分文档
    # tbweb_DISABLE_HOST_VALIDATE: true # 多域名情况禁用模版预览的域名校验
    
    # 鼎捷需求 钉钉端侧栏增加文档入口
    #SUBAPPS:
    #  projectPortal:
    #    config:
    #      PORTAL_EXTRA_TAB:
    #        - appId: "642e5a6bebc921fd1e1777d3"
    #          icon: "dingdoc"
    
    ############################################################################################
    # dingtalk集成相关特殊配置，在走完钉钉相关审批后获取这一组值，
    # 然后手动修改大/teambition/app/helm/values.prod.yaml 文件 ，并重启dingtalk 和 my-proxy服务
    ############################################################################################
    TB_PROJECT_API_CREDENTIAL:
    TB_PROJECT_API_SECRET:
    IS_DINGTALK: false
    DINGTALK_CORP_NAME:
    DINGTALK_AGENT_ID:
    DINGTALK_MINI_APP_ID:
    DINGTALK_CORP_ID:
    DINGTALK_SUB_CORP_ID:
    DINGTALK_APP_KEY:
    DINGTALK_APP_SECRET:
    DINGTALK_CLIENT_ID:
    DINGTALK_CLIENT_SECRET:
    useHttp: false
    #useHttp=true 时,orgId(钉钉企业orgId)必须填
    orgId:
    #钉钉集成才需要填以上信息
    ############################################################################################
    # 如果如果是上下游场景，钉钉有多个自建应用，上下游企业的应用需要配置下面的
    # 主企业不要配置在这里，主企业配置在上面 if else 里面 ，上下游企业配置在 MULTI_DINGTALK_APPS
    ############################################################################################
    SUPPORT_MULTI_DINGTALK_APP: false
    MULTI_DINGTALK_APPS:
    # 以下是一个示例配置
      # -
      #   NAME: 上下游企业名称
      #   AGENT_ID:
      #   AES_KEY: ihe0chphyj5z6lz22i2sab1mwn70pvasdllwwu6ocv9
      #   CORP_ID:
      #   APP_KEY:
      #   APP_SECRET:
      #   CREDENTIAL:
      #   SECRET:
    
    
    ############################################################################################
    # 微信登录配置
    ############################################################################################
    IS_WECHAT: false
    WECHAT_AGENT_ID:
    WECHAT_CLIENT_ID:
    WECHAT_CLIENT_SECRET:
    
    ############################################################################################
    # session key, 私有部署默认为： teambition_private_sid，如果用户有多套环境，比如正式环境为 tb.demo.com
    # 测试环境为 tbtest.demo.com, 为了避免不通环境 sessionkey 一致导致的用户问题，可以在测试环境中和正式环境
    # 配置不同的 key，正式环境为： teambition_private_sid， 测试环境为： teambition_private_test_sid
    ############################################################################################
    SESSION_KEY: teambition_private_sid
    SESSIOIN_MAX_AGE: 2592000000 # 1000 * 60 * 60 * 24 * 30
    FORCE_MODIRY_PASSWD_INTERVAL: 2592000000000  # 3w天
    
    ############################################################################################
    # 我的任务模块是否开启。如何要手动打开我的任务，将大values中的IS_MYTASK设置为true。并helm安装:
    # tb-todo-cloud, tb-todo-web, teambition2todo, teambition2todo-consumer, tb-tdp 服务
    ############################################################################################
    IS_MYTASK: true
    
    # 是否开启新的Todo应用
    USE_NEW_TODO_API: true
    
    ############################################################################################
    # 需要开启文件类型上传限制，默认为空数组，表示任意文件，可以添加文件后缀，例如xlsx,zip
    # 更新 tcs tbcore 服务
    ############################################################################################
    FILE_EXT_ALLOWED_LIST: [doc,docx,pdf,txt,xls,xlsx,ppt,pptx,jpg,jpeg,png,mp3,mp4,mkv,zip,tar,rar]
    
    ############################################################################################
    # 企业通讯录同步服务如果期望不使用企业邮箱账号碰撞，则配置 AESI_enableDingtalkSaveSourceEmail 值为false
    # 默认值为true 重新启动 aesi-previsioning 服务
    ############################################################################################
    AESI_enableDingtalkSaveSourceEmail: true
    
    ############################################################################################
    # 二开服务 accounts-third 相关配置, 修改后需重新启动 accounts-third 服务
    ############################################################################################
    ACCOUNTS_THIRD_ADMIN_EMAIL: "test@test.com" # 可通过 /third/admin 访问账号管理平台的管理员邮箱
    ACCOUNTS_THIRD_EMAIL_HOST: "" # 接收通知的邮件服务host
    ACCOUNTS_THIRD_EMAIL_PORT: "" #接收通知的邮件服务port
    ACCOUNTS_THIRD_EMAIL_ACCOUNT: "" #接收通知的邮件服务用户名
    ACCOUNTS_THIRD_EMAIL_PWD: "" # 接收通知的邮件服务密码
    ACCOUNTS_THIRD_EMAIL_TO_EMAIL: "" #接收通知邮件的邮箱
    
    ############################################################################################
    # 如果需要关闭 /login 和 /local/login 则配置 TRAEFIK_DISABLE_ACCOUNT_LOGIN 为 true，默认值为 false
    # 执行一下命令重新启动 traefik-ingress 让配置生效：
    # helm uninstall traefik-ingress && helm install traefik-ingress traefik-ingress -f values.prod.yaml
    ############################################################################################
    TRAEFIK_DISABLE_ACCOUNT_LOGIN: false
    
    ############################################################################################
    # tbcore 相关配置
    ############################################################################################
    TBCORE_DINGTALK_DOC_DISABLE: false  #控制项目顶部菜单“文档”、任务关联选项中的“钉钉文档”、字段类型“钉钉文档”是否显示
    TBCORE_CUSTOM_APPLICATION_LIMIT: 10
    TBCORE_PROJECT_TASKFLOW_LIMIT: 20  # 项目工作流数量限制
    
    ############################################################################################
    # 安全围栏相关配置
    ############################################################################################
    IP_FENCE_ENABLE: false #开启安全围栏, 默认 false
    IP_FENCE_CLIENT_CHECK_ENABLED: false # 开启安全围栏端管控, 默认 false
    
    ############################################################################################
    # SMTP邮箱发送服务配置，可以用在mailguy和监控告警中
    ############################################################################################
    SMTP_ACCOUNT:
    SMTP_PASSWORD:
    SMTP_ADDRESS:
    SMTP_PORT:
    IGNORE_EMAIL_IMG_TAGS: false #过滤邮件内图片
    # EMAIL_FOOTER: '自定义<br><a href="xxx">xxx</a>' # 邮件底部信息完全自定义(html)
    
    # 默认不填，允许ntlm加密方式在node v18中运行，则 NTLM_ENABLED: true
    NTLM_ENABLED:
    
    ############################################################################################
    # 邮件个性化配置
    ############################################################################################
    # 公司 logo
    COMPANY_LOGO: https://img.alicdn.com/imgextra/i3/O1CN011L5XIY1Rc2pK9q5OP_!!6000000002131-2-tps-332-74.png
    # 公司名称
    COMPANY_NAME: Teambition
    # 公司访问链接
    COMPANY_URL: https://teambition.com
    # 客户支持邮箱
    SUPPORT_EMAIL: support_tb@alibabacloud.com
    # 是否展示：了解更多 Teambition
    IS_SHOW_LEARN_MORE: true
    # 是否展示：什么是 Teambition
    IS_SHOW_LEARN_TB: true
    
    # 邮件任务自定义模版
    ACTIVITY_TEMPLATE_CUSTOM:
    #  subject: "[ [[projectOrOrganizationName]] ][ [[shortId]] ] [[content]]"
    #  headline: "[ [[projectOrOrganizationName]] ] [[content]]"
    #  subtitle: "【向上 向善 向阳】研发子系统：项目研发过程中的任务管理系统，主要用于研发活动、需求、缺陷、Checklist等任务"
    #  activityRule: "count:7"
    
    TB_CODE_SSRF_WHITE_IPS: [ 127.0.0.1 ]
    
    
    SOA_AUTHORIZATION_TOKEN: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfYXBwSWQiOiI1ZTgwYmQxNmZjNTY5NjExODRkYjZhM2MifQ.kMUDaQigRDo_Vr7ICNLqx26ARVHb7x7G2ZKYJZgdr5s
    
    # 是否同步TB任务到钉钉日历，私有部署默认不开，如果需要开，改成 True，并且找小笃开下钉钉灰度标
    SUPPORT_TB_TASK_SYNC_TO_DINGTALK_CALENDAR: false
    
    # 是否开启强制双因素认证，如果要开，改成 true，开了之后，密码登录时若未绑定双因素认证，会跳转绑定
    ENABLE_FORCE_TWO_FACTOR: false
    
    # 登录失败锁定时间
    LOGIN_FAILED_TIME: 3600
    # 登录失败锁定次数
    LOGIN_FAILED_COUNT: 5
    
    # 是否需要自定义登录页内容
    CUSTOM_INTERFACE:
    #  title: # 自定义网页标签标题
    #  logo:  # 自定义登录页 logo
    #    text: # 如果是文字版标题，加这个
    #    url: # 如果是图片标题，加这个
    #    link: # 点击标题的额外跳转
    #  privacyPolicy:
    #    url: # 隐私政策地址，如果有需要就配一下
    #  extraHTML: # 额外的 html，可以结合 extraCSS 用于定制登录页内容
    #  extraCSS: # 额外的 css，可以结合 extraHTML 用于定制登录页内容，且可以按需更改页面内已有内容的样式
    
    # 是否禁用发送邮件邀请项目成员，默认不关
    DISABLE_SEND_EMAIL_FOR_INVITE_PROJECT_MEMBER: false
    
    # TB 一些资源限制
    RESOURCE_QUANTITY_LIMIT_SUBTASK: 2000 # 子任务数量，最多开到 5000，不然会有渲染问题
    RESOURCE_QUANTITY_LIMIT_PROJECT: 500000 # 企业下项目数量
    RESOURCE_QUANTITY_LIMIT_PROJECT_TASKLIST: 100 # 项目下任务分数量，最多开到 200
    RESOURCE_QUANTITY_LIMIT_PROJECT_MEMBER: 2000 # 项目下成员数量，最多开到 10000
    
    # 是否开启强制登录时邮箱认证，如果要开，改成 true，开了之后，每次登录输入密码之后还要输入邮箱验证码
    ENABLE_FORCE_EMAIL_TWO_FACTOR: false
    
    # 协作全景中项目数量的限制
    CROSS_PROJECT_LIMIT: 300
    
    # 企业定制预览功能
    # EXTRA_PREVIEW_RENDERS:
    # - FILE_EXTENSIONS: ["xlsx"] # 支持的文件后缀，多个用逗号分隔
    #   IFRAME_URL: "https://www.baidu.com?file={downloadUrl}" # iframe地址，可以用变量模版支持downloadUrl, 这个downloadUrl可能返回的302
    #   PRIORITY: 100
    
    # 禁用父子任务多归属
    DISABLE_SUBTASK_ANOTHER_PROJECT: false #如果开启了use-searcher-tasklayer-v2（支持筛选指定任务层级）灰度标，则禁用父子任务多归属
    
    # 专属版私有部署功能列表
    # 操作日志导出
    ENABLE_ORGANIZATION_LOG_EXPORT: false
    # 安全水印
    ENABLED_APPLICATION_WATERMARK: false
    # 安全围栏
    ENABLED_APPLICATION_NETWORK_SEGMENTS: false
    # 多语言
    ENABLED_APPLICATION_CUSTOM_TRANSLATION: false
    
    # 钉钉文档默认复制策略: OnlyRelation 仅复制关系  \ PartDocOfTaskRelation 关联了任务的知识库 \ Full 全部知识库
    DING_DOC_DEFAULT_COPY_STRATEGY: OnlyRelation
    
    # 搜索权重设置，用户反馈搜索不准确时可进行调整
    # SEARCH_SCORE:
    #   DISABLED: false  # 禁用搜索权重
    #   UPDATED_SCALE: 60 # 更新时间因子，在该时间范围*2外的项目和任务搜索分会降低
    #   UPDATED_WEIGHT: 4 # 更新时间权重
    #   PROJECT_MEMBER_WEIGHT: 2 # 项目成员权重
    #   CREATE_OR_EXECUTE_WEIGHT: 2 # 创建或执行成员权重
    #   INVOlVE_MEMBER_WEIGHT: 2 # 参与成员权重
    #   AT_ME_WEIGHT: 1 # 我@的权重
    #   NOT_DONE_WEIGHT: 1 # 未完成
    #   NOT_ARCHIVED_WEIGHT: 1 # 未归档
    #   PRIORITY_WEIGHT: 0.5 # 优先级
    ```
    
2.  **nginx配置文件详情**
    

登录172.16.61.138、172.16.61.55服务器查看

*   **主配置文件存放位置/etc/nginx/nginx.conf** 
    
*   **子配置文件位置/conf.d/**
    

```javascript
//etc/nginx/nginx.conf/web.conf文件内容 
server {
    access_log /teambition/log/nginx/access.log main;  //日志信息
    error_log /teambition/log/nginx/error.log error;   //错误日志
    listen       80  default_server;  //监听80
    server_name  172.16.61.50;        //匹配ip地址
    proxy_max_temp_file_size 0;       //禁用 Nginx 缓存代理响应内容到临时文件
    location / {
        proxy_set_header  TB-Host $http_host;    //自定义请求头
        proxy_set_header   Referer $http_referer;   //原始请求头传给后端服务
        proxy_pass http://urbs-internal;  //反向代理到upstream
        proxy_set_header Upgrade $http_upgrade; //支持 WebSocket 协议升级
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header X-Real-IP $remote_addr; //设置请求头为客户端的真实 IP 地址
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; //记录客户端及中间代理的 IP 链
    }
}
```

```javascript
//etc/nginx/nginx.conf/striker.conf文件内容
server {
    access_log /teambition/log/nginx/access_file.log main; //日志信息
    error_log /teambition/log/nginx/error_file.log error;  //错误日志
    listen 4443;  //监听4443
    server_name 172.16.61.50;  //匹配ip地址

    location / {
        proxy_set_header  TB-Host $http_host; //自定义请求头
        proxy_set_header   Referer $http_referer; //原始请求头传给后端服
        proxy_pass http://urbs-internal/tbs/tcs; //反向代理到upstream
        proxy_set_header X-Real-IP $remote_addr; //设置客户端真实 IP 到请求头
        proxy_set_header X-Forwarded-For $remote_addr; //设置请求来源 IP，便于后端识别
        proxy_http_version 1.1;  //协议版本为HTTP/1.1
        proxy_redirect off;      //禁止自动修改后端跳转地址
        proxy_buffering off;     //关闭缓冲，启用流式传输
        proxy_connect_timeout    600; //设置连接后端超时时间为600秒
        proxy_read_timeout       600; //设置读取后端响应的超时时间为600秒
        proxy_send_timeout       600; //设置发送请求到后端的超时时间为600秒
    }
}
```

```javascript
//etc/nginx/nginx.conf/upstraem.conf文件内容 
upstream urbs-internal {
    server 172.16.61.55:30080 fail_timeout=5s; //后端服务器的地址和端口，并设置一个失败探测的超时时间
    server 172.16.61.138:30080 fail_timeout=5s;
}
```

1.  **keepalived配置文件详情**
    

登录172.16.61.138、172.16.61.55服务器查看

*   **配置文件位置/etc/keepalived/keepalived.conf**
    

```javascript
! Configuration File for keepalived
vrrp_script chk_nginx_port {  //健康检查
    script "ss -tuln | grep -q ':8000'"  //监听8000端口
    interval 3  //3秒监听一次
    weight -20  //检测失败优先级减20
    fall 2      //失败两次表示服务异常
    rise 2      //连续成功两次服务正常
}
vrrp_instance VI_1 {
   state MASTER  //备节点设置为BACKUP
   interface eth0  //网卡设备接口名称
   mcast_src_ip 172.16.61.138  //主备调换
   unicast_peer {
      172.16.61.55  //主备调换
}
virtual_router_id 51 //虚拟路由组id
priority 100  //当前优先级，备节点设置比这个值小即可
advert_int 1  //报文发送间隔时间
authentication {
auth_type PASS //密码认证
auth_pass 1111
}
track_script {  //健康检查脚本绑定到当前VRRP实例
chk_nginx_port
}
virtual_ipaddress {
172.16.61.50    //虚拟IP地址
}
}
```

```javascript
! Configuration File for keepalived
vrrp_script chk_nginx_port {  //健康检查
    script "ss -tuln | grep -q ':8000'"  //监听8000端口
    interval 3   //3秒监听一次
    weight -20   //检测失败优先级减20
    fall 2       //失败两次表示服务异常
    rise 2       //连续成功两次服务正常
}
vrrp_instance VI_1 {
   state BACKUP  //备节点设置为BACKUP
   interface eth0  //网卡设备接口名称
   mcast_src_ip 172.16.61.55  //主备调换
   unicast_peer {
       172.16.61.138  //主备调换
}
virtual_router_id 51 //虚拟路由组id
priority 90    //优先级
advert_int 1   //报文发送间隔时间
authentication {
auth_type PASS //密码认证
auth_pass 1111
}
track_script {
chk_nginx_port  //健康检查脚本绑定到当前VRRP实例
}
virtual_ipaddress {
172.16.61.50    //虚拟IP地址
}
}
```