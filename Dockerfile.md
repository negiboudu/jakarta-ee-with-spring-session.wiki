# Dockerfileの中身
以下の内容でDockerfileを作成し、payara5フォルダ内トップ階層に配置して実行し、Dockerイメージを作成した。

```Dockerfile
FROM openjdk:11.0.12-jdk-buster
COPY . /opt/payara5
# COPY ./*.war /opt/payara5/glassfish/domains/domain1/autodeploy
EXPOSE 80 4848

# set credentials to admin/admin 

RUN echo 'AS_ADMIN_PASSWORD=' >> /opt/tmpfile
RUN echo 'AS_ADMIN_NEWPASSWORD=admin' >> /opt/tmpfile
RUN echo 'AS_ADMIN_PASSWORD=admin' >> /opt/pwdfile

RUN /opt/payara5/bin/asadmin start-domain && \
    /opt/payara5/bin/asadmin --user admin --passwordfile /opt/tmpfile change-admin-password && \
    /opt/payara5/bin/asadmin --user admin --passwordfile /opt/pwdfile enable-secure-admin

# cleanup
RUN rm /opt/tmpfile
RUN rm /opt/pwdfile

ENTRYPOINT ["/opt/payara5/bin/asadmin","start-domain","--verbose"]
```

- `EXPOSE 80`は、リクエスト転送をわかりやすくするために、payaraのデフォルトのポート8080ではなく、80でLISTENするようにしたため。payaraの管理コンソールのConfigurations > Network Listenersから変更できる。
- 途中にあるRUNコマンドは、管理コンソールを使えるようにするために追加した。しかしこの対応をしたあとに「localhost:4848」にブラウザからアクセスすると、「https://〜」となり、なりすましている不正なサイトとみなされてしまうが、構わず続行すれば管理コンソールにログインできる。
- 最後のENTRYPOINTに付与している`--verbose`オプションがないとバックグラウンドでPayaraが動く。バックグラウンドで動くとコマンドがそこで終了になりコンテナが終了してしまうのでつけている。

# Dockerイメージの作成に使ったコマンド
```bash
docker buildx build -t negiboudu/test1 --platform linux/amd64 .
```
- `--platform`オプションは、AWS ECSで動かせるように、AMD64アーキテクチャ用にビルドするために付与した。M1チップのMac（ARMアーキテクチャ）でビルドしたので。