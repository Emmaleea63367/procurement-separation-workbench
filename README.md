# 设备采购中的身份权限冲突与双人验收

采购与资产以订单和到货修订往来。目录提供任职、培训和核过的人身对应。默认只以事件记录中的稳定编号定位对象。 数据只在本地演练使用。

## 运行

使用 Python 3.11 标准库、SQLite 3.40。没有需要下载的 Python 包。资料服务默认监听回环地址。它提供来源观测和独立收件箱。

```sh
python3 peer.py --port 8765 --store intake.sqlite3
```

另开终端查询可用流，或运行本地资料服务测试。

```sh
curl --fail --silent http://127.0.0.1:8765/health
python3 -m unittest -v
```

## 容器运行

以下命令从当前目录构建镜像并启动资料服务。镜像固定为 Python 3.11.14，首次构建会取得公开基础镜像。端口仅映射到宿主机的回环地址，收件记录保存在命名卷。

```sh
docker build -t procurement-separation-workbench . && \
  docker run --rm -p 127.0.0.1:8765:8765 -v procurement-separation-workbench-data:/data procurement-separation-workbench
```

服务启动后仍可从宿主机查询上述 `/health` 地址。构建镜像后可以独立运行资料和接口测试。

```sh
docker run --rm --network none procurement-separation-workbench python3 -m unittest -v
```

## 来源协议

`GET /feeds/<source>` 返回来源对应的 `records` 与最后返回的 `cursor`。`after` 是互不通用的单来源游标，返回比它新的记录。`through` 是本次可观察到的最晚时刻，包含边界，仅由读取方指定。时间是样本共同参考点起算的秒数，`at` 是对方记录的发生时刻，`seen` 是报文到达的时刻。记录按 `seen` 递送，`record` 是来源给出的原始字段。

| 来源 | 记录 |
| --- | --- |
| `assets` | `post` |
| `directory` | `attribution-correction`、`authorization-change`、`role`、`training` |
| `orders` | `delivery`、`inspection`、`purchase` |

经费和设备分类由订单给出。`scope` 包含 `institution`、`fund`、`category`；岗位来源可标明需要 `training`。目录的 `effective` 表示归属判断开始适用的时刻，事件什么时候到达仍按 `seen`。到货修订是验收所见的器材版本。资产回执按 `request`、`order` 和 `receipt_revision` 对应。`received` 仍在处理，`entered` 为已经入账，`not-entered` 为没有入账。

## 本地收件箱

`POST /inbox/<peer>/<request>` 保存 JSON 对象，返回 202 表示已记下。同一收件方重复提交相同编号和内容时返回同样的回执。同一编号换内容返回 409。`GET /inbox/<peer>/<request>` 可查询收件内容，未登记返回 404。收件箱回执与各来源流提供的业务状态各自独立。

- `assets`。入账与复核请求注明订单、到货修订及验收引用。
