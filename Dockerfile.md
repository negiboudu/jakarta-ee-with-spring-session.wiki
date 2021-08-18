# Dockerfileの中身
以下の内容でDockerfileを作成し、payara5フォルダ内トップ階層に配置して実行し、Dockerイメージを作成した。

```Dockerfile
FROM openjdk:11.0.12-jre-buster
COPY . /opt/payara5
EXPOSE 4848 8080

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

- 途中にあるRUNコマンドは、管理コンソールを使えるようにするために追加した。しかしこの対応をしたあとに「localhost:4848」にブラウザからアクセスすると、「https://〜」となり、なりすましている不正なサイトとみなされてしまうが、構わず続行すれば管理コンソールにログインできる。
- 最後のENTRYPOINTに付与している`--verbose`オプションがないとバックグラウンドでPayaraが動く。バックグラウンドで動くとコマンドがそこで終了になりコンテナが終了してしまうのでつけている。

# Dockerイメージの作成に使ったコマンド
```bash
docker buildx build -t negiboudu/jakartaee-with-springsession-amd64 --platform linux/amd64 .
```
- `--platform amd64`は、AWS ECSで動かせるように、AMD64アーキテクチャ用にビルドするオプション。M1チップのMac（ARMアーキテクチャ）でビルドしたので。