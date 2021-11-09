- 文档写作人:rectinajh< [hua.jiang@deeper.network](mailto:hua.jiang@deeper.network)>
- 状态:手稿
- 时间:2021-10-13
- 参考实现:[https://github.com/deeper-chain/deeper-chain](https://github.com/deeper-chain/deeper-chain)

## 1.1. 摘要

本文档描述了 DeeperChain 节点提供的 JSON-RPC 接口，包括每个函数调用的参数类型、属性和可能的返回值。

Mainnet Websocket JSON-RPC：wss://mainnet-deeper-chain.deeper.network

Testnet Websocket JSON-RPC：wss://mainnet-dev.deeper.network

Testnet HTTP JSON-RPC: https://mainnet-dev-http.deeper.network

Postman调试接口生成的文档：

[https://documenter.getpostman.com/view/7013053/UV5TGzdF#09cdbd70-ee65-41f8-98ff-cedc52f36708](https://documenter.getpostman.com/view/7013053/UV5TGzdF#09cdbd70-ee65-41f8-98ff-cedc52f36708)

[JSON-RPC Interfaces for DeeperChain Nodes](https://www.notion.so/JSON-RPC-Interfaces-for-DeeperChain-Nodes-713922b5d8ad43babfd3c6dc3d0d40d6)

## 1.2. 规格

JSON-RPC 是一种无状态、轻量级的远程过程调用 (RPC) 协议。该规范主要定义了几种数据结构及其处理规则。它与传输无关，因为这些概念可以在同一进程中、通过sockets、通过 http 或在许多不同的消息传递环境中使用。使用 JSON (RFC 4627) 作为数据格式。

指定 JSON-RPC 方法中的所有参数都是必需的，除非另有明确说明（可选）。返回值是可选的，表示返回null的可能性。此外，JSON-RPC API 也可通过 WebSocket 协议提供。

由 pubsub 指示的某些 API 专门通过 WebSocket 协议进行通信并遵循发布订阅模式。客户端需要通过指定方法订阅这些 API。然后发布者为相应的订阅（在“方法”字段中定义）创建响应消息并生成订阅 ID，该 ID 可以是整数或字符串。客户端需要跟踪该 ID 才能取消订阅消息。

请求:

`{
    "id": 1,
    "jsonrpc": "2.0",
    "method": <METHOD>,
    "params": [
        <PARAMS>
    ]
}`

返回:

`{
    "jsonrpc": "2.0",
    "method": <SUBSCRIPTION>,
    "params": {
        "result": <RESULT>,
        "subscription": <ID>
    }
}`

本文档包含有关如何使用 pubsub API 的示例。

## 1.2. 安全

向公众公开 RPC 调用可能会造成被大量攻击，例如拒绝服务攻击，必须仔细考虑。 有很多 RPC 方法不应该（或很少）直接公开。 这些方法被认为是不安全的，并被明确突出显示。

此规范的实现必须默认禁用 JSON API，并应提供四个不同的标志（分别用于 RPC/TCP 和 RPC/WebSocket 接口）以启用 API 的特定部分。 两个标志用于仅向本地公开安全和不安全的 PRC，以及两个标志用于向所有接口公开安全和不安全的 RPC。

[安全及不安全的 API](https://www.notion.so/b8efebe2a3cb4f2bb91b2130d61ff2e1)

警告：启用 --public-unsafe-{rpc/ws} 是危险的，应该避免。

## 1.3. 错误

每个命名空间都指定了可以返回的可能错误类型的 RPC 错误代码范围。 本文档中定义了已知的错误类型，某些 API 可能会返回未定义的错误消息。 定义的错误消息可能会扩展和更改。

## 1.4. 常见类型

本文档引用了常用类型，以大写字母表示，如以下小节中所定义。

1.4.1.String
字符序列：“值”

1.4.2. U32 / U64 / U128
无符号整数。

U32 - 32 位无符号整数（最小值：0，最大值：4294967295）。
U64 - 64 位无符号整数（最小值：0，最大值：18446744073709551615）。
U128 - 一个 128 位无符号整数（最小值：0，最大值：340282366920938463463374607431768211455）。
1.4.3.布尔值
布尔类型，可以为真或假。

1.4.4.MAP
一个键/值对象，其中键是字符串，值是任意类型。每个 API 都定义了自己的值类型。

{
"key": "value1",
“key2”：“value2”
}
1.4.5.ARRAY
包含不同数量items的对象。

[“item1”，“item2”]

1.4.6.十六进制公开元数据或可用于管理区块链网络的系统 RPC API。
表示十六进制编码数据的不同大小的字符串。包含 0x 前缀以指示十六进制编码。

此类型仅包含字符 [a-fA-F0-9]。

1.4.7.HASH
表示 32 字节、十六进制编码的 Blake2 哈希的字符串。包含 0x 前缀以指示十六进制编码。

此类型共有 66 个字符，仅包含字符 [a-fA-F0-9]，但 0x 前缀除外。

## 目录：

- [1.5. System](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15-system)
    - [1.5.1. System Errors](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#151-system-errors)
    - [1.5.2. `system_name`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#152-system_name)
        - [1.5.2.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1521-parameter)
        - [1.5.2.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1522-response)
        - [1.5.2.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1523-example)
    - [1.5.3. `system_version`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#153-system_version)
        - [1.5.3.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1531-parameter)
        - [1.5.3.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1532-response)
        - [1.5.3.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1533-example)
    - [1.5.4. `system_chain`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#154-system_chain)
        - [1.5.4.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1541-parameter)
        - [1.5.4.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1542-response)
        - [1.5.4.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1543-example)
    - [1.5.5. `system_chainType`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#155-system_chaintype)
        - [1.5.5.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1551-parameter)
        - [1.5.5.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1552-response)
        - [1.5.5.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1553-example)
    - [1.5.6. `system_properties`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#156-system_properties)
        - [1.5.6.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1561-parameter)
        - [1.5.6.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1562-response)
        - [1.5.6.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1563-example)
    - [1.5.7. `system_health`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#157-system_health)
        - [1.5.7.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1571-parameter)
        - [1.5.7.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1572-response)
        - [1.5.7.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1573-example)
    - [1.5.8. `system_localPeerId`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#158-system_localpeerid)
        - [1.5.8.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1581-parameter)
        - [1.5.8.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1582-response)
        - [1.5.8.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1583-example)
    - [1.5.9. `system_localListenAddresses`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#159-system_locallistenaddresses)
        - [1.5.9.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1591-parameter)
        - [1.5.9.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1592-response)
        - [1.5.9.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1593-example)
    - [1.5.10. `system_peers`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1510-system_peers)
        - [1.5.10.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15101-parameter)
        - [1.5.10.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15102-response)
        - [1.5.10.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15103-example)
    - [1.5.11. `system_networkState`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1511-system_networkstate)
    - [1.5.12. `system_addReservedPeer`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1512-system_addreservedpeer)
        - [1.5.12.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15121-parameter)
        - [1.5.12.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15122-response)
        - [1.5.12.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15123-example)
    - [1.5.13. `system_removeReservedPeer`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1513-system_removereservedpeer)
        - [1.5.13.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15131-parameter)
        - [1.5.13.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15132-response)
        - [1.5.13.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15133-example)
    - [1.5.14. `system_nodeRoles`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1514-system_noderoles)
        - [1.5.14.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15141-parameter)
        - [1.5.14.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15142-response)
        - [1.5.14.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15143-example)
    - [1.5.15. `system_syncState`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1515-system_syncstate)
        - [1.5.15.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15151-parameter)
        - [1.5.15.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15152-response)
        - [1.5.15.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15153-example)
    - [1.5.16. `system_accountNextIndex`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1516-system_accountnextindex)
        - [1.5.16.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15161-parameter)
        - [1.5.16.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15162-response)
        - [1.5.16.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15163-example)
    - [1.5.17. `system_dryRun`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1517-system_dryrun)
        - [1.5.17.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15171-parameter)
        - [1.5.17.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#15172-response)
- [1.6. Babe](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#16-babe)
    - [1.6.1. `babe_epochAuthorship`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#161-babe_epochauthorship)
        - [1.6.1.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1611-parameter)
        - [1.6.1.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1612-response)
        - [1.6.1.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1613-example)
- [1.7. Grandpa](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#17-grandpa)
    - [1.7.1. `grandpa_roundState`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#171-grandpa_roundstate)
        - [1.7.1.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1711-parameter)
        - [1.7.1.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1712-response)
        - [1.7.1.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1713-example)
    - [1.7.2. `grandpa_proveFinality`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#172-grandpa_provefinality)
        - [1.7.2.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1721-parameter)
        - [1.7.2.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1722-response)
        - [1.7.2.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1723-example)
    - [1.7.3. `grandpa_subscribeJustifications` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#173-grandpa_subscribejustifications-pubsub)
        - [1.7.3.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1731-parameter)
        - [1.7.3.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1732-response)
        - [1.7.3.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1733-example)
    - [1.7.4. `grandpa_unsubscribeJustifications` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#174-grandpa_unsubscribejustifications-pubsub)
        - [1.7.4.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1741-parameter)
        - [1.7.4.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1742-response)
        - [1.7.4.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1743-example)
- [1.8. Author](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#18-author)
    - [1.8.1. Common types](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#181-common-types)
        - [1.8.1.1. Key types](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1811-key-types)
        - [1.8.1.2. Author Errors](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1812-author-errors)
    - [1.8.2. `author_submitExtrinsic`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#182-author_submitextrinsic)
        - [1.8.2.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1821-parameter)
        - [1.8.2.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1822-response)
    - [1.8.3. `author_pendingExtrinsics`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#183-author_pendingextrinsics)
        - [1.8.3.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1831-parameter)
        - [1.8.3.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1832-response)
    - [1.8.4. `author_removeExtrinsic`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#184-author_removeextrinsic)
        - [1.8.4.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1841-parameter)
        - [1.8.4.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1842-response)
    - [1.8.5. `author_insertKey`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#185-author_insertkey)
        - [1.8.5.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1851-parameter)
        - [1.8.5.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1852-response)
        - [1.8.5.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1853-example)
    - [1.8.6. `author_rotateKeys`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#186-author_rotatekeys)
        - [1.8.6.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1861-parameter)
        - [1.8.6.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1862-response)
        - [1.8.6.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1863-example)
    - [1.8.7. `author_hasSessionKeys`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#187-author_hassessionkeys)
        - [1.8.7.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1871-parameter)
        - [1.8.7.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1872-response)
        - [1.8.7.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1873-example)
    - [1.8.8. `author_hasKey`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#188-author_haskey)
        - [1.8.8.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1881-parameter)
        - [1.8.8.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1882-response)
        - [1.8.8.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1883-example)
    - [1.8.9. `author_submitAndWatchExtrinsic` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#189-author_submitandwatchextrinsic-pubsub)
        - [1.8.9.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1891-parameter)
        - [1.8.9.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1892-response)
        - [1.8.9.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1893-example)
    - [1.8.10. `author_unwatchExtrinsic` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1810-author_unwatchextrinsic-pubsub)
        - [1.8.10.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#18101-parameter)
        - [1.8.10.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#18102-response)
        - [1.8.10.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#18103-example)
- [1.9. Chain](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#19-chain)
    - [1.9.1. Chain Errors](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#191-chain-errors)
    - [1.9.2. `chain_getHeader`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#192-chain_getheader)
        - [1.9.2.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1921-parameter)
        - [1.9.2.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1922-response)
        - [1.9.2.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1923-example)
    - [1.9.3. `chain_getBlock`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#193-chain_getblock)
        - [1.9.3.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1931-parameter)
        - [1.9.3.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1932-response)
        - [1.9.3.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1933-example)
    - [1.9.4. `chain_getBlockHash`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#194-chain_getblockhash)
        - [1.9.4.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1941-parameter)
        - [1.9.4.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1942-response)
        - [1.9.4.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1943-example)
    - [1.9.5. `chain_getFinalizedHead`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#195-chain_getfinalizedhead)
        - [1.9.5.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1951-parameter)
        - [1.9.5.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1952-response)
        - [1.9.5.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1953-example)
    - [1.9.6. `chain_subscribeAllHeads` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#196-chain_subscribeallheads-pubsub)
        - [1.9.6.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1961-parameter)
        - [1.9.6.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1962-response)
        - [1.9.6.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1963-example)
    - [1.9.7. `chain_unsubscribeAllHeads` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#197-chain_unsubscribeallheads-pubsub)
        - [1.9.7.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1971-parameter)
        - [1.9.7.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1972-response)
        - [1.9.7.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1973-example)
    - [1.9.8. `chain_subscribeNewHeads` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#198-chain_subscribenewheads-pubsub)
        - [1.9.8.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1981-parameter)
        - [1.9.8.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1982-response)
        - [1.9.8.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1983-example)
    - [1.9.9. `chain_unsubscribeNewHeads` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#199-chain_unsubscribenewheads-pubsub)
        - [1.9.9.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1991-parameter)
        - [1.9.9.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1992-response)
        - [1.9.9.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1993-example)
    - [1.9.10. `chain_subscribeFinalizedHeads` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1910-chain_subscribefinalizedheads-pubsub)
        - [1.9.10.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#19101-parameter)
        - [1.9.10.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#19102-response)
        - [1.9.10.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#19103-example)
    - [1.9.11. `chain_unsubscribeFinalizedHeads` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1911-chain_unsubscribefinalizedheads-pubsub)
        - [1.9.11.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#19111-parameter)
        - [1.9.11.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#19112-response)
        - [1.9.11.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#19113-example)
- [1.10. Offchain](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#110-offchain)
    - [1.10.1. Offchain Errors](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1101-offchain-errors)
    - [1.10.2. Storage kinds](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1102-storage-kinds)
    - [1.10.3. `offchain_localStorageSet`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1103-offchain_localstorageset)
        - [1.10.3.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11031-parameter)
        - [1.10.3.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11032-response)
        - [1.10.3.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11033-example)
    - [1.10.4. `offchain_localStorageGet`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1104-offchain_localstorageget)
        - [1.10.4.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11041-parameter)
        - [1.10.4.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11042-response)
        - [1.10.4.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11043-example)
- [1.11. State](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111-state)
    - [1.11.1. State Errors](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1111-state-errors)
    - [1.11.2. Common types](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1112-common-types)
        - [1.11.2.1. State Errors](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11121-state-errors)
    - [1.11.3. `state_call`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1113-state_call)
    - [1.11.4. `state_getPairs`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1114-state_getpairs)
        - [1.11.4.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11141-parameter)
        - [1.11.4.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11142-response)
        - [1.11.4.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11143-example)
    - [1.11.5. `state_getKeysPaged`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1115-state_getkeyspaged)
        - [1.11.5.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11151-parameter)
        - [1.11.5.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11152-response)
        - [1.11.5.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11153-example)
    - [1.11.6. `state_getStorage`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1116-state_getstorage)
        - [1.11.6.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11161-parameter)
        - [1.11.6.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11162-response)
        - [1.11.6.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11163-example)
    - [1.11.7. `state_getStorageHash`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1117-state_getstoragehash)
        - [1.11.7.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11171-parameter)
        - [1.11.7.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11172-response)
        - [1.11.7.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11173-example)
    - [1.11.8. `state_getStorageSize`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1118-state_getstoragesize)
        - [1.11.8.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11181-parameter)
        - [1.11.8.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11182-response)
        - [1.11.8.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11183-example)
    - [1.11.9. `state_getMetadata`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1119-state_getmetadata)
        - [1.11.9.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11191-parameter)
        - [1.11.9.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11192-response)
        - [1.11.9.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11193-example)
    - [1.11.10. `state_getRuntimeVersion`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11110-state_getruntimeversion)
        - [1.11.10.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111101-parameter)
        - [1.11.10.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111102-response)
        - [1.11.10.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111103-example)
    - [1.11.11. `state_queryStorage`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11111-state_querystorage)
        - [1.11.11.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111111-parameter)
        - [1.11.11.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111112-response)
        - [1.11.11.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111113-example)
    - [1.11.12. `state_getReadProof`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11112-state_getreadproof)
        - [1.11.12.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111121-parameter)
        - [1.11.12.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111122-response)
        - [1.11.12.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111123-example)
    - [1.11.13. `state_subscribeRuntimeVersion` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11113-state_subscriberuntimeversion-pubsub)
        - [1.11.13.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111131-parameter)
        - [1.11.13.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111132-response)
        - [1.11.13.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111133-example)
    - [1.11.14. `state_unsubscribeRuntimeVersion` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11114-state_unsubscriberuntimeversion-pubsub)
        - [1.11.14.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111141-parameter)
        - [1.11.14.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111142-response)
        - [1.11.14.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111143-example)
    - [1.11.15. `state_subscribeStorage` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11115-state_subscribestorage-pubsub)
        - [1.11.15.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111151-parameter)
        - [1.11.15.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111152-response)
        - [1.11.15.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111153-example)
    - [1.11.16. `state_unsubscribeStorage` (pubsub)](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11116-state_unsubscribestorage-pubsub)
        - [1.11.16.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111161-parameter)
        - [1.11.16.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111162-response)
        - [1.11.16.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#111163-example)
- [1.12. Child State](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#112-child-state)
    - [1.12.1. `childstate_getKeys`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1121-childstate_getkeys)
        - [1.12.1.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11211-parameter)
        - [1.12.1.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11212-response)
    - [1.12.2. `childstate_getStorage`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1122-childstate_getstorage)
        - [1.12.2.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11221-parameter)
        - [1.12.2.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11222-response)
    - [1.12.3. `childstate_getStorageHash`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1123-childstate_getstoragehash)
        - [1.12.3.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11231-parameter)
        - [1.12.3.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11232-response)
    - [1.12.4. `childstate_getStorageSize`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1124-childstate_getstoragesize)
        - [1.12.4.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11241-parameter)
        - [1.12.4.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11242-response)
- [1.13. Engine](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#113-engine)
    - [1.13.1. Engine Errors](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1131-engine-errors)
    - [1.13.2. `engine_createBlock`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1132-engine_createblock)
    - [1.13.3. `engine_finalizeBlock`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1133-engine_finalizeblock)
- [1.14. Payment](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#114-payment)
    - [1.14.1. Payment Errors](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1141-payment-errors)
    - [1.14.2. `payment_queryInfo`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1142-payment_queryinfo)
        - [1.14.2.1. Parameters](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11421-parameters)
        - [1.14.2.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11422-response)
- [1.15. Contracts](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#115-contracts)
    - [1.15.1. Contracts Errors](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1151-contracts-errors)
    - [1.15.2. `contracts_call`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1152-contracts_call)
    - [1.15.3. `contracts_getStorage`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1153-contracts_getstorage)
        - [1.15.3.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11531-parameter)
        - [1.15.3.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11532-response)
    - [1.15.4. `contracts_rentProjection`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1154-contracts_rentprojection)
- [1.16. BABE](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#116-babe)
    - [1.16.1. BABE Errors](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1161-babe-errors)
    - [1.16.2. `babe_epochAuthorship`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1162-babe_epochauthorship)
        - [1.16.2.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11621-parameter)
        - [1.16.2.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11622-response)
- [1.17. Sync](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#117-sync)
    - [1.17.1. `sync_state_genSyncSpec`](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#1171-sync_state_gensyncspec)
        - [1.17.1.1. Parameter](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11711-parameter)
        - [1.17.1.2. Response](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11712-response)
        - [1.17.1.3. Example](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#11713-example)

## **1.5. System模块**

公开元数据或可用于管理区块链网络的系统 RPC API。

### **1.5.1. System Errors**

RPC 错误代码在 2000 - 2999 范围内。 没有指定已知的错误类型。

### **1.5.2. `system_name`**

获取节点的实现名称。

### **1.5.2.1. Parameter**

无

### **1.5.2.2. Response**

`STRING` - 节点名字

### **1.5.2.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_name", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "parity-polkadot",
  "id": 1
}`

### **1.5.3. `system_version`**

获取节点实现的版本。 应该是一个语义化的版本控制的字符串。

### **1.5.3.1. Parameter**

无

### **1.5.3.2. Response**

`STRING` - 节点的版本

### **1.5.3.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_version", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "0.7.20",
  "id": 1
}`

### **1.5.4. `system_chain`**

获取链的类型，以字符串标识符形式给出。

### **1.5.4.1. Parameter**

无

### **1.5.4.2. Response**

`STRING` - 链的名字.

### **1.5.4.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_chain", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "Kusama CC3",
  "id": 1
}`

### **1.5.5. `system_chainType`**

获取链的类型

### **1.5.5.1. Parameter**

无

### **1.5.5.2. Response**

- `STRING` - 链的类型.

### **1.5.5.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_chainType", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "Live",
  "id": 1
}`

### **1.5.6. `system_properties`**

获取一组自定义属性作为 JSON 对象，在链规范中定义。

### **1.5.6.1. Parameter**

无

### **1.5.6.2. Response**

- `MAP` - (可选)
    - `STRING`: `STRING` - 属性名和值

### **1.5.6.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_properties", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": {
    "ss58Format": 2,
    "tokenDecimals": 12,
    "tokenSymbol": "KSM"
  },
  "id": 1
}`

### **1.5.7. `system_health`**

返回节点的健康状态。

节点在以下情况下被认为是健康的：

- 连接到一些对等点（除非在开发模式下运行）。
- 不执行主同步。

### **1.5.7.1. Parameter**

无

### **1.5.7.2. Response**

- `MAP`
    - `"isSyncing"`: `BOOL` - 节点是否同步.
    - `"peers"`: `U32` - 节点连接的数量.
    - `"shouldHavePeers"`: `BOOL` - 这个节点应该有任何对等点。 对于本地链或在没有发现的情况下运行时可能为假.

### **1.5.7.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_health", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": {
    "isSyncing": false,
    "peers": 46,
    "shouldHavePeers": true
  },
  "id": 1
}`

### **1.5.8. `system_localPeerId`**

返回节点的 base58 编码 PeerId。

### **1.5.8.1. Parameter**

无

### **1.5.8.2. Response**

- `STRING` - base58 编码 PeerId

### **1.5.8.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_localPeerId", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "12D3KooWNU8nVAimt6DgxTKUqt4gQwZMJ6AWhjXCZbYbDEg5Wwg9",
  "id": 1
}`

### **1.5.9. `system_localListenAddresses`**

返回本地节点正在侦听的 libp2p 多地址。

地址包括带有本地 PeerId 的尾随 `/p2p/`，因此适合传递给 `system_addReservedPeer` 或作为引导节点地址。

### **1.5.9.1. Parameter**

无

### **1.5.9.2. Response**

- `ARRAY`
    - `STRING` - A multiaddress.

### **1.5.9.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_localListenAddresses", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": ["/ip4/127.0.0.1/tcp/30333/p2p/12D3KooWNU8nVAimt6DgxTKUqt4gQwZMJ6AWhjXCZbYbDEg5Wwg9"],
  "id": 1
}`

### **1.5.10. `system_peers`**

返回当前连接的节点

### **1.5.10.1. Parameter**

无

### **1.5.10.2. Response**

- `ARRAY` - (可选)
    - `MAP`
        - `"PeerId"`: `STRING` - Peer ID.
        - `"roles"`: `STRING` - 节点的角色. 以下值之一是可能的：
            - `"NONE"` - 无网.
            - `"FULL"` - 全节点，不参与共识
            - `"LIGHT"` - 轻客户端节点
            - `"AUTHORITY"` - 作为authority节点
        - `"protocolVersion"`: `U32` - 协议版本.
        - `"bestHash"`: `HEX` - 节点best区块哈希。
        - `"bestNumber"`: `U64` - 节点 best区块数量.

### **1.5.10.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_peers", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": [
    {
      "bestHash": "0x603b65f208656860f7d31f494896ac2ddcff37674442a84dfbcc1de0eacd83e2",
      "bestNumber": 1193270,
      "peerId": "QmTjJKhuLXKg9CfKkgGgJrzZ7LVfSmSUkQqFfZk1prF7LE",
      "protocolVersion": 6,
      "roles": "AUTHORITY"
    },
    {
      "bestHash": "0x603b65f208656860f7d31f494896ac2ddcff37674442a84dfbcc1de0eacd83e2",
      "bestNumber": 1193270,
      "peerId": "Qme89h5f5MkdN37R173z5GSJVBVSGeUriSrp4u3Y2ZRmUv",
      "protocolVersion": 6,
      "roles": "AUTHORITY"
    }
  ],
  "id": 1
}`

### **1.5.11. `system_networkState`**

注意：此 API 是未来保留的，规范将被调整。

### **1.5.12. `system_addReservedPeer`**

**警告**：此方法 [不安全]

添加保留节点。 字符串参数应编码一个 `p2p` multiaddr。

`/ip4/198.51.100.19/tcp/30333/p2p/QmSk5HQbn6LhUwDiNMseVUjuRYhEtYj4aUZ6WfWoGURpdV` 是一个带有 PeerId 的有效传递 multiaddr 的示例。

### **1.5.12.1. Parameter**

- `STRING` - Multiaddr添加.

### **1.5.12.2. Response**

无

### **1.5.12.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_addReservedPeer", "params":["/ip4/198.51.100.19/tcp/30333/p2p/QmSk5HQbn6LhUwDiNMseVUjuRYhEtYj4aUZ6WfWoGURpdV"]}' http://localhost:9933`

返回

`{
  "jsonrpc": "2.0",
  "result": null,
  "id": 1
}`

### **1.5.13. `system_removeReservedPeer`**

**Warning**: This method is [UNSAFE](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#Safety).

删除保留节点。 该字符串应仅编码 PeerIde.g. `QmSk5HQbn6LhUwDiNMseVUjuRYhEtYj4aUZ6WfWoGURpdV`.

### **1.5.13.1. Parameter**

- `STRING` - 要删除的 Peer ID.

### **1.5.13.2. Response**

无.

### **1.5.13.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_removeReservedPeer", "params":["QmSk5HQbn6LhUwDiNMseVUjuRYhEtYj4aUZ6WfWoGURpdV"]}' http://localhost:9933`

返回：

`{
  "jsonrpc": "2.0",
  "result": null,
  "id": 1
}`

### **1.5.14. `system_nodeRoles`**

返回节点运行的角色。

### **1.5.14.1. Parameter**

无

### **1.5.14.2. Response**

- `ARRAY`
    - `STRING` - 以下值之一是可能的:
        - `"Full"` - 该节点是全节点.
        - `"LightClient"` - 节点是轻客户端.
        - `"Authority"` - 该节点是 authority节点.
        - `"UnknownRole"`: `ARRAY` - 未知角色后跟任意字节值.
            - `U8` - 未定义值.

### **1.5.14.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_nodeRoles", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": ["Authority"],
  "id": 1
}`

### **1.5.15. `system_syncState`**

返回节点同步的状态。

### **1.5.15.1. Parameter**

无

### **1.5.15.2. Response**

- `MAP`
    - `"currentBlock"`: `U32` - 当前最佳区块高度.
    - `"highestBlock"`: `U32` - 已知的最高区块高度.
    - `"startingBlock"`: `U32` - 起始区块高度.

### **1.5.15.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_syncState", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": {
    "currentBlock": 2614956,
    "highestBlock": 2614956,
    "startingBlock": 2614925
  },
  "id": 1
}`

### **1.5.16. `system_accountNextIndex`**

返回给定帐户的下一个有效索引（又名nonce）。

此方法考虑了当前池中所有待处理的交易，如果池中没有找到交易，它会回退以从运行时查询索引（又名状态nonce）。

别名: `account_nextIndex`

### **1.5.16.1. Parameter**

- `STRING` - 账户地址.

### **1.5.16.2. Response**

- `U64` - 账户的nonce值.

### **1.5.16.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "system_accountNextIndex", "params":["FJaSzBUAJ1Nwa1u5TbKAFZG5MBtcUouTixdP7hAkmce2SDS"]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": 35,
  "id": 1
}`

### **1.5.17. `system_dryRun`**

Dry run an extrinsic返回一个 SCALE 编码的 `ApplyExtrinsicResult`.

### **1.5.17.1. Parameter**

- `HEX` - The raw, SCALE 编码 extrinsic.
- `HASH` - 指示状态的块哈希。 Null 表示当前状态。

### **1.5.17.2. Response**

- `HEX` - The SCALE 编码 `ApplyExtrinsicResult`.

## **1.6. Babe模块**

Babe RPC API.

### **1.6.1. `babe_epochAuthorship`**

Returns data about which slots (primary or secondary) can be claimed in the current epoch with the key in the keystore.

返回有关在当前epoch中声明哪些插槽（主要或次要）的数据可以使用keystore中的密钥。

### **1.6.1.1. Parameter**

无

### **1.6.1.2. Response**

- `MAP`
    - `STRING`: `MAP` - authority节点的地址.
        - `"primary"`: `ARRAY` - 可以声明的主要插槽。
            - `U64`
        - `"secondary"`: `ARRAY` - 可以声明的次要插槽。
            - `U64`
        - `"secondary_vrf"`: `ARRAY` - 次要VRF 插槽可以被声明的。
            - `U64`

### **1.6.1.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "babe_epochAuthorship", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": {
    "1bsPcS69W1Mz3ZJimGn2dipzYh1S16bD2V4JsFVVP3u27tA": {
      "primary": [],
      "secondary": [],
      "secondary_vrf": [267645497, 267646635, 267646719, 267647175, 267647610]
    }
  },
  "id": 1
}`

## **1.7. Grandpa**

Grandpa RPC API.

### **1.7.1. `grandpa_roundState`**

返回当前最佳轮次状态以及正在进行的背景轮次的状态。

### **1.7.1.1. Parameter**

无

### **1.7.1.2. Response**

- `MAP`
    - `"setId"`: `U32`
    - `"best"`: `RoundState`
    - `"background"`: `ARRAY`
        - `RoundState`

`RoundState` is defined as:

- `MAP`
    - `"round"`: `U32`
    - `"totalWeight"`: `U32`
    - `"thresholdWeight"`: `U32`
    - `"prevotes"`: `Votes`
    - `"precommits"`: `Votes`

`Votes` is defined as:

- `MAP`
    - `"currentWeight"`: `U32`
    - `"missing"`: `ARRAY`
        - `STRING` - authority节点的地址.

### **1.7.1.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "grandpa_roundState", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": {
    "background": [],
    "best": {
      "precommits": {
        "currentWeight": 0,
        "missing": [
          "1342Tr5GgVmEFZB9EQh4CvBwZukc8b9wWkf1jWURRNx5DHd",
          "1878HXjkN7yHw63iKqhW5d7Q7MfhceaS5sZmADBW32WRHLq",
          "16gGqUnuCFPHHc6W34EznXe2FNcy6V8KzM9VymRF1EiKMKoG",
          "16ist66RDhSo3DoTQ3scCSWPvMCrVeDMa7uqmMLvsGHGcVtz",
          "16jY7XReiowJ2MwiF9nFKomCQPJfykwnBu3hqJM25FqYiyfC"
        ]
      },
      "prevotes": {
        "currentWeight": 0,
        "missing": [
          "1342Tr5GgVmEFZB9EQh4CvBwZukc8b9wWkf1jWURRNx5DHd",
          "1878HXjkN7yHw63iKqhW5d7Q7MfhceaS5sZmADBW32WRHLq",
          "16gGqUnuCFPHHc6W34EznXe2FNcy6V8KzM9VymRF1EiKMKoG",
          "16ist66RDhSo3DoTQ3scCSWPvMCrVeDMa7uqmMLvsGHGcVtz",
          "16jY7XReiowJ2MwiF9nFKomCQPJfykwnBu3hqJM25FqYiyfC"
        ]
      },
      "round": 8329,
      "thresholdWeight": 157,
      "totalWeight": 234
    },
    "setId": 238
  },
  "id": 1
}`

### **1.7.2. `grandpa_proveFinality`**

Prove finality提供的区块范围。 如果范围内没有已知的最终区块，则返回 NULL。 如果未提供权限集，则将尝试当前权限。

### **1.7.2.1. Parameter**

- `HASH` - 区块哈希指示开始的范围。
- `HASH` - 区块哈希指示结束的范围。
- `U64` - (可选) 权限集 ID。

### **1.7.2.2. Response**

- `HEX` - (可选) 最终证明的 SCALE 编码数组。

### **1.7.2.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "grandpa_proveFinality", "params":["0xd8c6bfd22432e1fdf2fbe4e6f32fb650b7bb5a9c4c992d53129bd64882f50290", "0xa324b88c18fb7109af79f03de4eee88bd6207376a085898c82d67b7d1a35ac41", 244]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "0x044e8e00c93905add716002173aa62feb3...83666edbb4da7ae3573c962f710f6e8500",
  "id": 1
}`

### **1.7.3. `grandpa_subscribeJustifications` (pubsub)**

返回由Grandpa模块最近完成的区块。

此端点通过 Websocket 协议（`grandpa_justifications` 订阅）进行通信。

### **1.7.3.1. Parameter**

None.

### **1.7.3.2. Response**

- `HEX` - 区块本身.

### **1.7.3.3. Example**

请求:

`{
  "id": 1,
  "jsonrpc": "2.0",
  "method": "grandpa_subscribeJustifications",
  "params": []
}`

返回:

`{
  "jsonrpc": "2.0",
  "method": "grandpa_justifications",
  "params": {
    "result": "0xa01600000...0df166000",
    "subscription": "E6lixkMvbRHl4xf0"
  }
}`

### **1.7.4. `grandpa_unsubscribeJustifications` (pubsub)**

取消订阅理由观看。

### **1.7.4.1. Parameter**

- `STRING` or `U32` - 订阅者 ID，取决于订阅初始化。

### **1.7.4.2. Response**

- `BOOL` - `true` 如果订阅者已取消订阅，如果没有提供此类订阅者，则为 false。

### **1.7.4.3. Example**

请求:

`{
  "id": 1,
  "jsonrpc": "2.0",
  "method": "grandpa_unsubscribeJustifications",
  "params": ["FO4PWcGOGLxuESDw"]
}`

返回:

`{
  "jsonrpc": "2.0",
  "result": true,
  "id": 1
}`

## **1.8. Author**

Authoring RPC API.

### **1.8.1. Common types**

### **1.8.1.1. Key types**

DeeperChain根据其用例将密钥分为不同类型。 以下变体可用。

- `"babe"` - Babe functionality.
- `"gran"` - GRANDPA functionality.
- `"acco"` - Controlling an account.
- `"aura"` - Aura functionality.
- `"imon"` - *ImOnline* functionality.
- `"audi"` - Authority discovery functionality.
- `"dumy"` - 对测试有用.

### **1.8.1.2. Author Errors**

RPC 错误代码在“1000”-“1999”范围内。以下已知错误类型是可能的：

- *错误格式*
    - 发生：不正确的外部格式。
    - RPC 代码：1001
    - RPC 消息：“外部格式无效：${details}”
        - *${details}*：错误信息的详细信息。
- *确认*
    - 发生：验证错误。
    - RPC 代码：1002
    - RPC 消息：“外部验证错误：${details}”
        - *${details}*：错误信息的详细信息。
- *水池*
    - *无效交易*
        - 发生：交易无效。
        - RPC 代码：1010
        - RPC 消息：“无效交易”
    - *未知交易*
        - 发生：交易未知。
        - RPC 代码：1011
        - RPC 消息：“未知的交易有效性”
    - *暂时禁止*
        - 发生：交易被暂时禁止。
        - RPC 代码：1012
        - RPC 消息：“交易被暂时禁止”
    - *已经引用*
        - 发生：交易已经导入。
        - RPC 代码：1013
        - RPC 消息：“交易已导入”
    - *太低优先级*
        - 发生：事务的优先级太低。
        - RPC 代码：1014
        - RPC 消息：“该交易的优先级太低，无法替换池中已有的另一个交易”
    - *循环检测*
        - 发生：检测到一个循环。
        - RPC 代码：1015
        - RPC 消息：“检测到循环”
    - *立即丢弃*
        - 发生：达到交易池限制。
        - RPC 代码：1016
        - RPC 消息：“由于限制，交易无法进入池”
- *不支持的密钥类型*
    - 发生：密钥类型 ID 有一些不受支持的加密。
    - RPC 代码：1017
    - RPC 消息：“给定密钥类型的加密未知，请将公钥添加到请求中以成功插入密钥”

### **1.8.2. `author_submitExtrinsic`**

**警告**：此方法 [不安全]

提交一个extrinsic以包含在一个区块中。

### **1.8.2.1. Parameter**

- `HEX` - 一个 SCALE 编码 extrinsic.

### **1.8.2.2. Response**

- `HASH` - the extrinsic的交易哈希结果。.

### **1.8.3. `author_pendingExtrinsics`**

返回所有等待交易，可能按发送交易人分组。

### **1.8.3.1. Parameter**

无

### **1.8.3.2. Response**

- `ARRAY`
    - `HEX` - (可选) 一个 SCALE 编码 extrinsic.

### **1.8.4. `author_removeExtrinsic`**

**警告**：此方法 [不安全]

从池中删除给定的交易并暂时禁止它以防止重新导入。

### **1.8.4.1. Parameter**

以下任一类型：

- `ARRAY`
    - `HASH` - 要删除的交易哈希值。
- `HASH` - 要删除的交易哈希值。

### **1.8.4.2. Response**

- `ARRAY` - (可选)
    - `HEX` - 要删除的交易哈希值。

### **1.8.5. `author_insertKey`**

**警告**：此方法 [不安全]

将密钥插入keystore。

### **1.8.5.1. Parameter**

- `STRING` * key类型
- `HEX` - 种子
- `HEX` - 公钥

### **1.8.5.2. Response**

无

### **1.8.5.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "author_insertKey", "params":["dumy", "0x3fb882f70b4ddf5f8923f4a2d3b30a20f79bc0c5de212c1a8977f4972272db8d", "0x5ebf69cfbb4914711f70ff3b9e7455f7d5006b15f220d011387038cf4fb1593e"]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": null,
  "id": 1
}`

### **1.8.6. `author_rotateKeys`**

**警告**：此方法 [不安全]

生成新的会话密钥并返回相应的公钥。

### **1.8.6.1. Parameter**

无

### **1.8.6.2. Response**

- `HEX` - 一个 SCALE 编码, 串联键。

### **1.8.6.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "author_rotateKeys", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "0x8c0baa0b4cf42e669a3805c1d6405926c9adf0691f854a6ddaffde3abc1dbd6b7c70cc7d2a731186ec54e26e0b0509667376d818643a5969549e44a76dc42f5a041b0120d2fc6d686e1bec66f596ddcce78da4029a23b3c213c55d2a064e9c26a20ab338080835b845e71573c3197795b729a1015b504a8352ee7dcbce92296c28bcc393e3cb1b18f597c597a458e21f706374e75f35445132977a66519d731d",
  "id": 1
}`

### **1.8.7. `author_hasSessionKeys`**

检查密钥库是否具有给定会话公钥的私钥。

### **1.8.7.1. Parameter**

- `HEX` - 一个 SCALE 编码, 串联键。

### **1.8.7.2. Response**

- `BOOL` -如果可以找到所有私钥，则返回 true，否则返回 false。

### **1.8.7.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "author_hasSessionKeys", "params":["0x8c0baa0b4cf42e669a3805c1d6405926c9adf0691f854a6ddaffde3abc1dbd6b7c70cc7d2a731186ec54e26e0b0509667376d818643a5969549e44a76dc42f5a041b0120d2fc6d686e1bec66f596ddcce78da4029a23b3c213c55d2a064e9c26a20ab338080835b845e71573c3197795b729a1015b504a8352ee7dcbce92296c28bcc393e3cb1b18f597c597a458e21f706374e75f35445132977a66519d731d"]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": true,
  "id": 1
}`

### **1.8.8. `author_hasKey`**

检查密钥库是否具有给定公钥和密钥类型的私钥。

### **1.8.8.1. Parameter**

- `HEX` - 公钥
- `STRING` * [Key](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#Key-types) 类型

### **1.8.8.2. Response**

- `BOOL` - 如果可以找到所有私钥，则返回 true，否则返回 false。

### **1.8.8.3. Example**

Request:

`// Request
curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "author_hasKey", "params":["0x5ebf69cfbb4914711f70ff3b9e7455f7d5006b15f220d011387038cf4fb1593e", "dumy"]}' http://localhost:9933`

Response:

`{
  "jsonrpc": "2.0",
  "result": true,
  "id": 1
}`

### **1.8.9. `author_submitAndWatchExtrinsic` (pubsub)**

发送 extrinsic and watch.

此端点通过 Websocket 协议进行通信

(`author_extrinsicUpdate` 订阅).

### **1.8.9.1. Parameter**

- `HEX` - 一个 SCALE 编码 extrinsic.

### **1.8.9.2. Response**

返回以下外部状态之一：

- `"future"` - The extrinsic 是未来队列的一部分.
- `"ready"` - The extrinsic 是就绪队列的一部分.
- `MAP` - The extrinsic  已广播给给定的节点。
    - `"broadcast"`: `ARRAY`
        - `STRING` - The PeerId.
- `MAP` - The extrinsic 已包含在具有给定哈希的块中。
    - `"inBlock"`: `HASH` - 区块的哈希。
- `MAP` - 包含此交易的区块已被收回。
    - `"retracted"`: `HASH` - 区块的哈希。
- `MAP` - 已达到最终观察者的最大数量，正在删除旧观察者。
    - `"finalityTimeout"`: `HASH` - 区块的哈希。
- `MAP` - The extrinsic 已由 GRANDPA.
    - `"finalized"`: `HASH` - 区块的哈希。
- `MAP` - 池中的外部变量已被另一个提供相同标签的外部变量（例如，相同的发件人/随机数）替换。
    - `"usurped"`: `HASH` - extrinsic的哈希
- `"dropped"` - 由于限制，extrinsic已从池中删除。
- `"invalid"` - The extrinsic在当前状态下不再有效。

### **1.8.9.3. Example**

请求:

`{
  "id": 1,
  "jsonrpc": "2.0",
  "method": "author_submitAndWatchExtrinsic",
  "params": [
    "0x01d43593c715fdd31c61141abd04a99fd6822c8558854ccde39a5684e7a56da27d000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000bae32a8130ab7966a82a8a025e24d23f0244e606f34375f66855b105d1d2e25eca2e21855ba44e90bd48833638220a4a9ddd1b6ffa08a2424df1a8ffbd8b0d8f00"
  ]
}`

返回:

`{
    "jsonrpc": "2.0",
    "method": "author_extrinsicUpdate",
    "params": {
        "result": "ready",
        "subscription": 1
    }
}

{
    "jsonrpc": "2.0",
    "method": "author_extrinsicUpdate",
    "params": {
        "result": {
            "usurped": "0x01d43593c715fdd31c61141abd04a99fd6822c8558854ccde39a5684e7a56da27d0000000000000000000000000000000000000000000000000000000000000000050000000000000000000000000000001a19b6a160cd4f6ba18f9432255c018252e79759248b57e8e907ba3e87642e287581e10a1ced3004831908bb31d16740d6d35b536204540bd82fa23ebfd2608b00"
        },
        "subscription": 1
    }
}`

### **1.8.10. `author_unwatchExtrinsic` (pubsub)**

订阅 extrinsic 观察.

### **1.8.10.1. Parameter**

- `STRING` or `U32` - 订阅者 ID，取决于订阅初始化。

### **1.8.10.2. Response**

- `BOOL` - `true` 如果订阅者已取消订阅，如果没有提供此类订阅者，则为 false。

### **1.8.10.3. Example**

请求:

`{
  "jsonrpc": "2.0",
  "method": "author_unwatchExtrinsic",
  "params": [10],
  "id": 1
}`

返回:

`{
  "jsonrpc": "2.0",
  "result": true,
  "id": 1
}`

## **1.9. Chain**

Blockchain RPC API.

### **1.9.1. Chain Errors**

RPC 错误代码在 3000 - 3999 范围内。 没有指定已知的错误类型。

### **1.9.2. `chain_getHeader`**

获取中继链区块的头部。 如果没有提供区块哈希，则返回最新的区块头。

### **1.9.2.1. Parameter**

- `HASH` - (可选) 十六进制编码的块哈希。

### **1.9.2.2. Response**

- `MAP` - (可选).
    - `"parentHash"`: `HEX` - 父哈希。
    - `"number"`: `HEX` - 块号。
    - `"stateRoot"`: `HASH` - 默克尔根的状态
    - `"extrinsicsRoot"`: `HASH` -  extrinsics默克尔根.
    - `"digest"`: `MAP` - 对轻客户端或辅助数据有用的特定链数据摘要。
        - `"logs"`: `ARRAY` - 摘要中的日志列表。
            - `HEX` - 摘要中的日志列表。

### **1.9.2.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "chain_getHeader", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": {
    "digest": {
      "logs": [
        "0x064241424534020b000000497fb90f00000000",
        "0x05424142450101f4b34c2a153dc4912c859ac9542c4345911ed0c1cae18c9704d6566f2689ac158681adfd0410a9e1c97a50b0c455af1b4d5447cbd4c4da1a6ebcd53ee5d3ee89"
      ]
    },
    "extrinsicsRoot": "0x01f31561613c605d96d0572b7dda3884ccc2f9f890538974007eb610784216d9",
    "number": "0x12d2a9",
    "parentHash": "0x281270fff803f40aad2f5e6bc113f6814060cc2f435bf6e4526795ec9d73a62d",
    "stateRoot": "0xc51f09252a24f7965c892a4f57d5ec5985830ac90b32da0a045b92457ebc5b39"
  },
  "id": 1
}`

### **1.9.3. `chain_getBlock`**

获取中继链块的头部和主体。 如果没有提供区块哈希，则返回最新的区块体。

### **1.9.3.1. Parameter**

- `HASH` - (可选) 区块哈希

### **1.9.3.2. Response**

- `MAP` - (可选)
    - `"block"`: `MAP`
        - `"extrinsics"`: `ARRAY`
            - `HEX` - An extrinsic.
        - `"header"`: `MAP`
            - `"parentHash"`: `HASH` - 父 hash.
            - `"number"`: `HEX` - 区块数.
            - `"stateRoot"`: `HASH` - merkle root的状态
            - `"extrinsicsRoot"`: `HASH` - extrinsics 的root merkle
            - `"digest"`: `MAP` - 对轻客户端或辅助数据有用的特定链数据摘要。
                - `"logs"`: `ARRAY` - 摘要中的日志列表。
                    - `HEX` - Digest logs of opaque nature.
    - `"justification"`: `HEX` - (可选) The justification.

### **1.9.3.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "chain_getBlock", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": {
    "block": {
      "extrinsics": ["0x280402000bb0019c8b7001", "0x1c0409006a4b4b00", "0x1004140000"],
      "header": {
        "digest": {
          "logs": [
            "0x06424142453402610000007d7fb90f00000000",
            "0x0542414245010166b01406e966b6604ea996cda5355c5f24fffee6cb2082802105f136b456c9412855a0cce4058f08ccf9ce822cd94a6ae786037a8566310765a043a09514488a"
          ]
        },
        "extrinsicsRoot": "0x1ce1236c8262cead39a2a758fc4cdba0b918f309e5a8572c288c5ba2c16aa7a7",
        "number": "0x12d2dd",
        "parentHash": "0x78b7af6942c220ec33945f228f1e17383403561f8d7bbc02da2c79650f22fdbe",
        "stateRoot": "0xa6387842acac9315ad4424828f571c348a40bdfb9f9b4cb4951bcb76e43dacfb"
      }
    },
    "justification": null
  },
  "id": 1
}`

### **1.9.4. `chain_getBlockHash`**

获取标准链中“第 n 个”区块的哈希值。 如果没有提供参数，则返回最新的区块哈希。

Alias: `chain_getHead`

### **1.9.4.1. Parameter**

允许以下类型之一:

- `HEX` - (可选) 指示链中“第 n 个”块的值。
- `U32` - (可选) 指示链中“第 n 个”块的值。
- `ARRAY` - (可选) 多个值，其中每个值可以是以下类型之一:
    - `HEX` - 指示链中“第 n 个”块的值。
    - `U32` - 指示链中“第 n 个”块的值。

### **1.9.4.2. Response**

根据提供的参数，返回以下类型之一：

- `HASH` - (可选) 区块哈希
- `ARRAY`
    - `HASH` - (可选) 区块哈希

### **1.9.4.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "chain_getBlockHash", "params":[50, "0x64", 200]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": [
    "0x4fee9b1803132954978652e4d73d4ec5b0dffae3832449cd5e4e4081d539aa22",
    "0x46781d9a3350a0e02dbea4b5e7aee7c139331a65b2cd736bb45a824c2f3ffd1a",
    "0x0f82403bcd4f7d4d23ce04775d112cd5dede13633924de6cb048d2676e322950"
  ],
  "id": 1
}`

### **1.9.5. `chain_getFinalizedHead`**

获取标准链中最后一个最终区块的哈希值。

Alias: `chain_getFinalisedHead`

### **1.9.5.1. Parameter**

无

### **1.9.5.2. Response**

- `HASH` - 最后一个最终区块的哈希值。

### **1.9.5.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "chain_getFinalizedHead", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "0x00b8360db070d20fb2bc700a73240c65acb590d26ae8c477b0add48a3695bd35",
  "id": 1
}`

### **1.9.6. `chain_subscribeAllHeads` (pubsub)**

订阅所有区块头（新区块和最终区块）。

此端点通过 Websocket 协议（`chain_allHead` 订阅）进行通信。

### **1.9.6.1. Parameter**

无

### **1.9.6.2. Response**

- `MAP`
    - `"digest"`: `MAP`
        - `"logs"`: `ARRAY`
            - `HEX` - Digest item.
    - `"extrinsicsRoot"`: `HASH` - extrinsics的默克尔根
    - `"number"`: `HEX` - block数
    - `"parentHash"`: `HASH` - 父hash.
    - `"stateRoot"`: `HASH` - 状态root.

### **1.9.6.3. Example**

请求:

`{
  "jsonrpc": "2.0",
  "method": "chain_subscribeAllHeads",
  "params": [],
  "id": 1
}`

返回:

`{
  "jsonrpc": "2.0",
  "method": "chain_allHead",
  "params": {
    "result": {
      "digest": {
        "logs": [
          "0x0642414245b50101a300000082accc0f0000000056b7c762126decd0f4ea57564d468873831e92905fdd0b398c53240bb9df7e642b47b8af28e025257219acaa4c5065daa9e48d23451a0e046aba07be1666080de5889c4e698919bb735905ceafcb6d0af2d64377ad7a7dd6c0c85e3a6009780f",
          "0x054241424501015e0cf4e51a0395d88303ccdaeefec4c5384f7f8fa7dbd1dc57503b9d344c436891c9140baa0f65060f1f0a9e192fd4e8268475f8caeae7ce13490f34c9e5678d"
        ]
      },
      "extrinsicsRoot": "0x165cb92127cd5eef85ace0af1dbefd952b913858909b9cc4b35fa33d457a7c9c",
      "number": "0x25997e",
      "parentHash": "0xa777e05033d255b84180e96a0d1b0b04b7d118969b4d60f78750900278ed4774",
      "stateRoot": "0xd330701dc41b9c2c97cbb4cfaed3e59e6f94e3d896e4d9c904235c657091175b"
    },
    "subscription": 1
  }
}`

### **1.9.7. `chain_unsubscribeAllHeads` (pubsub)**

取消订阅观看所有区块头。

### **1.9.7.1. Parameter**

- `STRING` or `U32` - 订阅者 ID，取决于订阅初始化。

### **1.9.7.2. Response**

- `BOOL` - `true` 如果订阅者取消订阅，如果没有订阅者，则为 false。

### **1.9.7.3. Example**

请求:

`{
  "jsonrpc": "2.0",
  "method": "chain_unsubscribeAllHeads",
  "params": [3],
  "id": 1
}`

返回:

`{
  "jsonrpc": "2.0",
  "result": true,
  "id": 1
}`

### **1.9.8. `chain_subscribeNewHeads` (pubsub)**

订阅新的区块头。

此端点通过 Websocket 协议（`chain_newHead` 订阅）进行通信。

### **1.9.8.1. Parameter**

无

### **1.9.8.2. Response**

- `MAP`
    - `"digest"`: `MAP`
        - `"logs"`: `ARRAY`
            - `HEX` - A digest item.
    - `"extrinsicsRoot"`: `HASH` - extrinsics的默克尔根
    - `"number"`: `HEX` - 区块数
    - `"parentHash"`: `HASH` - 父 hash
    - `"stateRoot"`: `HASH` - 状态根

### **1.9.8.3. Example**

请求:

`{
  "jsonrpc": "2.0",
  "method": "chain_subscribeNewHeads",
  "params": [],
  "id": 1
}`

返回:

`{
  "jsonrpc": "2.0",
  "method": "chain_newHead",
  "params": {
    "result": {
      "digest": {
        "logs": [
          "0x06424142453402be00000024adcc0f00000000",
          "0x05424142450101eec7df1cd6e522d9e753a971f25bffd07646632a2cccc24ab8d6ca08d4313f0c8afc9fd4ec741ad677eeb373ad66c5a55e31f7f74d76d83d10763c30357f2883"
        ]
      },
      "extrinsicsRoot": "0xe83be686dc673d81624e105b4def1773631ba9b5d0bb21aff683cfe402c092d9",
      "number": "0x259a1e",
      "parentHash": "0x2bdf3aea35b4fbc9fae4a001821973d872bf7fae9acfd7d15deb86b7a31ccba3",
      "stateRoot": "0x1735078a466512f5c1275d13e5f2634e00b505aee5d673a4fd167630bf108a99"
    },
    "subscription": 2
  }
}`

### **1.9.9. `chain_unsubscribeNewHeads` (pubsub)**

取消订阅观看新的区块头。

### **1.9.9.1. Parameter**

- `STRING` or `U32` - 订阅者 ID，取决于订阅初始化。

### **1.9.9.2. Response**

- `BOOL` - `true` 如果订阅者取消订阅，如果没有订阅者，则为 false。

### **1.9.9.3. Example**

请求:

`{
  "jsonrpc": "2.0",
  "method": "chain_unsubscribeNewHeads",
  "params": [7],
  "id": 1
}`

返回:

`{
  "jsonrpc": "2.0",
  "result": true,
  "id": 1
}`

### **1.9.10. `chain_subscribeFinalizedHeads` (pubsub)**

订阅最终区块头。

此端点通过 Websocket 协议（`chain_finalizedHead` 订阅）进行通信。

### **1.9.10.1. Parameter**

无

### **1.9.10.2. Response**

- `MAP`
    - `"digest"`: `MAP`
        - `"logs"`: `ARRAY`
            - `HEX` - A digest item.
    - `"extrinsicsRoot"`: `HASH` - extrinsics的默克尔根
    - `"number"`: `HEX` - 区块数
    - `"parentHash"`: `HASH` - 父哈希
    - `"stateRoot"`: `HASH` - 状态根

### **1.9.10.3. Example**

请求:

`{
  "jsonrpc": "2.0",
  "method": "chain_subscribeFinalizedHeads",
  "params": [],
  "id": 1
}`

返回:

`{
  "jsonrpc": "2.0",
  "method": "chain_finalizedHead",
  "params": {
    "result": {
      "digest": {
        "logs": [
          "0x0642414245340251000000d2adcc0f00000000",
          "0x05424142450101c26bd718dc93364f14911ad1a9f946238b34ecc38723e00f3819a0440ad4c331a4a40009fffd5364998bbbcd85cec755156c09e45a36276ee0317c4720396385"
        ]
      },
      "extrinsicsRoot": "0xbd09c7fc3a39c11cd87992eb29c263c84f71c3bf42134a14834bc0b70ca69d02",
      "number": "0x259acc",
      "parentHash": "0xe06552be3f8126a6bc3c8bf5f6a7541f357eb7be86f0be48198356dd58c723c8",
      "stateRoot": "0x8f6fd73fb852009bfcce5df4b769f77a42eb401c545ba17e3fd183ac4decb5cf"
    },
    "subscription": 3
  }
}`

### **1.9.11. `chain_unsubscribeFinalizedHeads` (pubsub)**

取消订阅观看最终区块头。

### **1.9.11.1. Parameter**

- `STRING` or `U32` - 订阅者 ID，取决于订阅初始化。

### **1.9.11.2. Response**

- `BOOL` - `true` 如果订阅者取消订阅，如果没有订阅者，则为 false。

### **1.9.11.3. Example**

请求:

`{
  "jsonrpc": "2.0",
  "method": "chain_unsubscribeFinalizedHeads",
  "params": [5],
  "id": 1
}`

返回:

`{
  "jsonrpc": "2.0",
  "result": true,
  "id": 1
}`

## **1.10. Offchain**

Blockchain RPC API.

### **1.10.1. Offchain Errors**

RPC 错误代码在 5000 - 5999 范围内。 没有指定已知的错误类型。

### **1.10.2. Storage kinds**

以下存储类型可用：

- “PERSISTENT” - 不可恢复且不知道分叉。 这意味着即使该块（在该块（工作器被调用时）被恢复为非规范）（意味着该块被更长的链超越），由链下工作器设置的任何值都将保留。 该值可用于在新（具有相同块号的不同块）和未来块上重新运行的工作线程。 链下工作人员可以使用此存储来处理分叉并协调在不同分叉上运行的链下工作人员。
- "LOCAL" - 是可恢复的并且可以识别分叉。 这意味着如果该块被恢复为非规范，则由链下工作人员在某个块触发的任何值都将被恢复。 该值对于在下一个或任何未来块重新运行的工作程序不可用。

### **1.10.3. `offchain_localStorageSet`**

在给定的键和前缀下设置链下本地存储。

### **1.10.3.1. Parameter**

- `STRING` - [Storage](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#Storage-kinds)类型
- `HEX` - 键
- `HEX` - 值

### **1.10.3.2. Response**

无

### **1.10.3.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "offchain_localStorageSet", "params":["PERSISTENT","0x4B6579","0x56616C7565"]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": null,
  "id": 1
}`

### **1.10.4. `offchain_localStorageGet`**

在给定的键和前缀下获取链下本地存储。

### **1.10.4.1. Parameter**

- `STRING` - [Storage](https://github.com/w3f/PSPs/blob/master/PSPs/drafts/psp-6.md#Storage-kinds)类型
- `HEX` - 键

### **1.10.4.2. Response**

- `HEX` - (可选) 值

### **1.10.4.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "offchain_localStorageGet", "params":["PERSISTENT","0x4B6579"]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "0x56616c7565",
  "id": 1
}`

## **1.11. State**

State RPC API.

### **1.11.1. State Errors**

RPC 错误代码在 4000 - 4999 范围内。 没有指定已知的错误类型。

### **1.11.2. Common types**

### **1.11.2.1. State Errors**

注：此类型为未来保留，规格将有所调整。

### **1.11.3. `state_call`**

在块的状态下调用合约。

### **1.11.4. `state_getPairs`**

**警告**：此方法 [不安全]

返回带前缀的键，留空以获取所有键。

### **1.11.4.1. Parameter**

- `HEX` - 前缀。
- `HEX` - (可选) 区块哈希

### **1.11.4.2. Response**

- `ARRAY`
    - `ARRAY` - (可选)
        - `HEX` - 键
        - `HEX` - 值

### **1.11.4.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "state_getPairs", "params":["0x", null]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": [
    ["0x0b76934f4cc08dee01012d059e1b83eebbd108c4899964f707fdaffb82636065", "0x00"],
    ["0x11f3ba2e1cdd6d62f2ff9b5589e7ff816254e9d55588784fa2a62b726696e2b1", "0x7b000000"]
  ],
  "id": 1
}`

### **1.11.5. `state_getKeysPaged`**

**警告**：此方法 [不安全]

返回带有分页支持前缀的键。

### **1.11.5.1. Parameter**

- `HEX` - (可选) 前缀
- `U32` - 要返回的密钥数量。
- `HEX` - (可选) 下一个键应按字典顺序返回的存储键。
- `HASH` - (可选) 区块哈希。

### **1.11.5.2. Response**

- `ARRAY`
    - `HEX` - (可选) 存储键

### **1.11.5.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "state_getKeysPaged", "params":[null, 2]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": [
    "0x0b76934f4cc08dee01012d059e1b83ee5e0621c4869aa60c02be9adcc98a0d1d",
    "0x0b76934f4cc08dee01012d059e1b83eebbd108c4899964f707fdaffb82636065"
  ],
  "id": 1
}`

### **1.11.6. `state_getStorage`**

返回特定块状态下的存储条目。 如果未提供块哈希，则返回最新值。

### **1.11.6.1. Parameter**

- `HEX` - 存储键
- `HASH` - (可选) 区块哈希

### **1.11.6.2. Response**

- `HEX` - (可选) 存储值

### **1.11.6.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "state_getStorage", "params":["0xc2261276cc9d1f8598ea4b6a74b15c2f6482b9ade7bc6657aaca787ba1add3b458ad08561bd8f502d2ba488697d10b58aaa7c4097d4abb1c8861495348fd6970", null]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "0x00e40b54020000000000000000000000",
  "id": 1
}`

### **1.11.7. `state_getStorageHash`**

返回块状态下存储条目的哈希值。 如果未提供块哈希，则返回最新值。

### **1.11.7.1. Parameter**

- `HEX` - 存储键
- `HASH` - (可选) 区块哈希

### **1.11.7.2. Response**

- `HEX` - (可选) 存储条目的哈希值。

### **1.11.7.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "state_getStorageHash", "params":["0xc2261276cc9d1f8598ea4b6a74b15c2f6482b9ade7bc6657aaca787ba1add3b458ad08561bd8f502d2ba488697d10b58aaa7c4097d4abb1c8861495348fd6970", "0x579deccea7183c2afedbdaea59ad23e970458186afc4d57d5577842d4a219925"]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "0x7155ca82321b189fc7b9009d9a0c2ebffba28aad222e28986543f266a65064eb",
  "id": 1
}`

### **1.11.8. `state_getStorageSize`**

返回块状态下存储条目的大小。 如果未提供块哈希，则使用最新值。

### **1.11.8.1. Parameter**

- `HEX` - 存储键
- `HASH` - (可选) 区块哈希

### **1.11.8.2. Response**

- `U64` - (可选) 存储条目的大小（以字节为单位）。

### **1.11.8.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "state_getStorageSize", "params":["0xc2261276cc9d1f8598ea4b6a74b15c2f6482b9ade7bc6657aaca787ba1add3b458ad08561bd8f502d2ba488697d10b58aaa7c4097d4abb1c8861495348fd6970", null]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": 16,
  "id": 1
}`

### **1.11.9. `state_getMetadata`**

返回运行时元数据。

### **1.11.9.1. Parameter**

- `HASH` - (可选) 指示状态的块哈希。 NULL 表示当前状态。

### **1.11.9.2. Response**

- `HEX` - 作为不透明 blob 的运行时元数据。

### **1.11.9.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "state_getMetadata", "params":[null]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": "0x6d6574610c701853797374656...c696461746541747465737473",
  "id": 1
}`

### **1.11.10. `state_getRuntimeVersion`**

获取给定块的运行时版本。 如果未提供块哈希，则返回最新版本。

### **1.11.10.1. Parameter**

- `HEX` - (可选) 指示状态的块哈希。 NULL 表示当前状态。

### **1.11.10.2. Response**

- `MAP`
    - `"specName"`: `STRING` - 运行时的名称。
    - `"implName"`: `STRING` - 规范的实现名称。
    - `"authoringVersion"`: `U32` - 作者接口的版本。
    - `"specVersion"`: `U32` - 运行时规范的版本。
    - `"implVersion"`: `U32` - 规范的实现版本。
    - `"apis"`: `ARRAY` - 支持的 API 功能列表及其版本。
        - `ARRAY` - (可选)
            - `HEX` - 功能名称。
            - `U32` - 功能的版本。

### **1.11.10.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "state_getRuntimeVersion", "params":[]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": {
    "apis": [
      ["0xdf6acb689907609b", 2],
      ["0x37e397fc7c91f5e4", 1]
    ],
    "authoringVersion": 2,
    "implName": "parity-kusama",
    "implVersion": 0,
    "specName": "kusama",
    "specVersion": 1045
  },
  "id": 1
}`

### **1.11.11. `state_queryStorage`**

**警告**：此方法 [不安全]

从作为第二个参数给出的块开始查询历史存储条目（通过键）。

**注意**：第一个返回的结果包含所有键的初始存储状态。 数组中的后续值表示对先前状态（差异）的更改。

### **1.11.11.1. Parameter**

- `ARRAY` - 要查询的存储键列表。
    - `HEX` - 存储键
- `HEX` - 从哪里开始查询的块哈希。
- `HASH` - (可选) 到哪里结束查询的块哈希

### **1.11.11.2. Response**

- `ARRAY`
    - `MAP` - (可选)
        - `"block"`: `HASH` - 发生更改的块哈希。
        - `"changes"`: `ARRAY` - 键与其对应（更改）值之间的映射。
            - `ARRAY`
                - `HEX` - 存储键
                - `HEX` - 值

### **1.11.11.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "state_queryStorage", "params":[["0xf2794c22e353e9a839f12faab03a911bf68967d635641a7087e53f2bff1ecad3c6756fee45ec79ead60347fffb770bcdf0ec74da701ab3d6495986fe1ecc3027"], "0xa32c60dee8647b07435ae7583eb35cee606209a595718562dd4a486a07b6de15", null]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": [
    {
      "block": "0xe99c87d6efab57a98706c10fa4bc4d39feaf51ca62ac3bae7a67bf17c8c305ec",
      "changes": [
        [
          "0xf2794c22e353e9a839f12faab03a911bf68967d635641a7087e53f2bff1ecad3c6756fee45ec79ead60347fffb770bcdf0ec74da701ab3d6495986fe1ecc3027",
          "0xa80400fffe112179ba7e7a1549e6c45522901ab7ef7ee373c1797b0f58191c6b53c7831c0b00a0724e1809603153efe4c60f146d61b66d5c9f4a9b469291aa260899bd99083d755a28923d00ea56fa000000000000000000000000490f0600"
        ]
      ]
    }
  ],
  "id": 1
}`

### **1.11.12. `state_getReadProof`**

返回存储条目的证明

### **1.11.12.1. Parameter**

- `ARRAY`
    - `HEX` - 存储键
- `HASH` - (可选) 指示日期的块哈希。 NULL 表示当前状态。

### **1.11.12.2. Response**

- `MAP`
    - `"at"`: `HASH` - 该块已用于生成证明。
    - `"proof"`: `ARRAY`
        - `HEX` - 存储条目的证明。

### **1.11.12.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "state_getReadProof", "params":[["0x1a736d37504c2e3fb73dad160c55b2918ee7418a6531173d60d1f6a82d8f4d51c16ee72ac33a6a9e5e887792c26526f9cc080000"], null]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": {
    "at": "0x4f6b72413a242fb63b3637d2102d3f5d64319d9f9dd60cdc39aade2a093dfab5",
    "proof": [
      "0x650ee72ac33a6a9e5e887792c26526f9cc080000c4664dbd21a50bec286ed2ae25da8f41634778154b3ae6dbd93290bcae58f1dd600000000000000000000000000000000000",
      "0x80801080126002ea89025d2ff7332e6e13b01319e19154993e60db82ac22ce1c7084e19980fe72d495f75a1317c844a2bd7d3ec5c99ac7acf5d8e61096b8d2fe6152574ef2"
    ]
  },
  "id": 1
}`

### **1.11.13. `state_subscribeRuntimeVersion` (pubsub)**

运行时版本订阅。 为当前版本和每次升级创建一条消息。

此端点通过 Websocket 协议（`state_runtimeVersion` 订阅）进行通信。

### **1.11.13.1. Parameter**

无

### **1.11.13.2. Response**

- `MAP`
    - `"specName"`: `STRING` - 运行时的名称。
    - `"implName"`: `STRING` - 规范的实现名称。
    - `"authoringVersion"`: `U32` - 作者接口的版本。
    - `"specVersion"`: `U32` - 运行时规范的版本。
    - `"implVersion"`: `U32` - 规范的实现版本。
    - `"apis"`: `ARRAY` - 支持的 API 功能列表及其版本。
        - `ARRAY` - (可选)
            - `HEX` - 功能名称。
            - `U32` - 功能的版本。

### **1.11.13.3. Example**

请求:

`{
  "jsonrpc": "2.0",
  "method": "state_subscribeRuntimeVersion",
  "params": [],
  "id": 1
}`

返回:

`{
  "jsonrpc": "2.0",
  "method": "state_runtimeVersion",
  "params": {
    "result": {
      "apis": [
        ["0xdf6acb689907609b", 3],
        ["0x37e397fc7c91f5e4", 1]
      ],
      "authoringVersion": 2,
      "implName": "parity-kusama",
      "implVersion": 0,
      "specName": "kusama",
      "specVersion": 1062,
      "transactionVersion": 1
    },
    "subscription": 4
  }
}`

### **1.11.14. `state_unsubscribeRuntimeVersion` (pubsub)**

取消订阅观看运行时版本。

### **1.11.14.1. Parameter**

- `STRING` or `U32` - 订阅者 ID，取决于订阅初始化。

### **1.11.14.2. Response**

- `BOOL` - `true` 如果订阅者取消订阅，如果没有订阅者，则为 false。

### **1.11.14.3. Example**

请求:

`{
  "jsonrpc": "2.0",
  "method": "state_unsubscribeRuntimeVersion",
  "params": [5],
  "id": 1
}`

返回:

`{
  "jsonrpc": "2.0",
  "result": true,
  "id": 1
}`

### **1.11.15. `state_subscribeStorage` (pubsub)**

存储订阅。 如果指定了存储键，它会为每个更改指定存储键的块创建一条消息。 如果没有指定，则它为每个块创建一条消息。

此端点通过 Websocket 协议（`state_storage` 订阅）进行通信。

### **1.11.15.1. Parameter**

- `ARRAY` (可选)
    - `HEX` - 存储键

### **1.11.15.2. Response**

- `MAP`
    - `"block"`: `HASH` - 区块哈希
    - `"changes"`: `ARRAY`
        - `ARRAY`
            - `HEX` - 存储键
            - `HEX` - (可选) 新值

### **1.11.15.3. Example**

请求:

`{
  "jsonrpc": "2.0",
  "method": "state_subscribeStorage",
  "params": [],
  "id": 1
}`

返回:

`{
  "jsonrpc": "2.0",
  "method": "state_storage",
  "params": {
    "result": {
      "block": "0x7c29399516740ddbbb0d6bd9b34ed67bafe6bee31405d72be3b6b8db72172a0f",
      "changes": [
        ["0x0b76934f4cc08dee01012d059e1b83eebbd108c4899964f707fdaffb82636065", "0x00"],
        ["0x26aa394eea5630e07c48ae0c9558cef78a42f33323cb5ced3b44dd825fda9fcc", null],
        ["0xf68f425cf5645aacb2ae59b51baed9049b58374218f48eaf5bc23b7b3e7cf08a", "0x62952500"]
      ]
    },
    "subscription": 11
  }
}`

### **1.11.16. `state_unsubscribeStorage` (pubsub)**

取消订阅观看存储。

### **1.11.16.1. Parameter**

- `STRING` or `U32` - 订阅者 ID，取决于订阅初始化。

### **1.11.16.2. Response**

- `BOOL` - `true` 如果订阅者取消订阅，如果没有订阅者，则为 false。

### **1.11.16.3. Example**

请求:

`{
  "jsonrpc": "2.0",
  "method": "state_unsubscribeStorage",
  "params": [14],
  "id": 1
}`

返回:

`{
  "jsonrpc": "2.0",
  "result": true,
  "id": 1
}`

## **1.12. Child State**

### **1.12.1. `childstate_getKeys`**

**警告**：此方法 [不安全]

从指定的子存储返回键。 也可以根据前缀过滤键。

### **1.12.1.1. Parameter**

- `HEX` - 子存储密键。
- `HEX` - 要过滤的子存储键的前缀。 留空 ("") 以返回所有子存储键
- `HASH` - (可选) 指示状态的块哈希。 NULL 表示当前状态。

### **1.12.1.2. Response**

- `ARRAY`
    - `HEX` - (可选) 存储值

### **1.12.2. `childstate_getStorage`**

返回一个子存储条目。

### **1.12.2.1. Parameter**

- `HEX` - 子存储键。
- `HEX` - 子存储中的键。
- `HASH` - (可选) 指示状态的块哈希。 NULL 表示当前状态。

### **1.12.2.2. Response**

- `HEX` - (可选) 存储数据（如果找到）。

### **1.12.3. `childstate_getStorageHash`**

返回子存储条目的哈希值。

### **1.12.3.1. Parameter**

- `HEX` - 子存储键。
- `HEX` - 子存储中的键。
- `HASH` - (可选) 指示状态的块哈希。 NULL 表示当前状态。

### **1.12.3.2. Response**

- `HASH` - (可选) 子存储条目的哈希值（如果找到）。

### **1.12.4. `childstate_getStorageSize`**

返回子存储条目的大小。

### **1.12.4.1. Parameter**

- `HEX` - 子存储键。
- `HEX` - 子存储中的键。
- `HASH` - (可选) 指示状态的块哈希。 NULL 表示当前状态。

### **1.12.4.2. Response**

- `U64` - （可选）存储条目的大小（以字节为单位）（如果找到）。

## **1.13. Engine**

### **1.13.1. Engine Errors**

注：此类型为未来保留，规格将有所调整。

Engine RPC API.

### **1.13.2. `engine_createBlock`**

*注意：此 API 为未来保留，规范将调整。*。

指示手动密封作者任务创建一个新块。

### **1.13.3. `engine_finalizeBlock`**

*注意：此 API 为未来保留，规范将调整。*。

指示手动密封作者任务完成一个块。

## **1.14. Payment**

Payment PRC API.

### **1.14.1. Payment Errors**

注：此类型为未来保留，规格将有所调整。

### **1.14.2. `payment_queryInfo`**

查询有关给定块的外部费用的已知数据。 该值可以通过调用 `TransactionPaymentApi_query_info` 运行时方法来确定

此方法无法了解扩展的内部结构，例如提示。 它仅将外部解释为一些编码值，并考虑其权重和长度、运行时的外部基本权重以及当前费用乘数。

### **1.14.2.1. Parameters**

- `HEX` - SCALE 编码extrinsic.
- `HEX` - (可选) 指示状态的块哈希。 NULL 表示当前状态。

### **1.14.2.2. Response**

- `U128` - the extrinsic交易费.

## **1.15. Contracts**

Contracts RPC API.

### **1.15.1. Contracts Errors**

注：此类型为未来保留，规格将有所调整。

### **1.15.2. `contracts_call`**

注意：此 API 是未来保留的，规范将被调整。

### **1.15.3. `contracts_getStorage`**

- 注意：此API为未来保留，规范将调整。 *

返回特定区块地址给出的合约中指定存储密钥下的值。 如果未提供块 chash，则返回最新值。

### **1.15.3.1. Parameter**

- `HEX` - 公钥
- `HEX` -存储键
- `HASH` - 区块哈希

### **1.15.3.2. Response**

- `HEX` - (可选) 存储键的值。

### **1.15.4. `contracts_rentProjection`**

注意：此 API 是未来保留的，规范将被调整。

## **1.16. BABE**

BABE RPC API.

### **1.16.1. BABE Errors**

注：此类型为未来保留，规格将有所调整。

### **1.16.2. `babe_epochAuthorship`**

- 注意：此API为未来保留，规范将调整。 *

返回有关可以使用密钥存储中的密钥在当前纪元中声明哪些插槽（主要或次要）的数据。

### **1.16.2.1. Parameter**

无

### **1.16.2.2. Response**

- `ARRAY`
    - `ARRAY`
        - `HEX` - 可以声明插槽的公钥。
        - `MAP`
            - `"primary"`: `ARRAY` - 可以声明的主要插槽数组。
                - `U64` - (可选)
            - `"secondary"`: `ARRAY` - 可以声明的辅助插槽数组。
                - `U64` - (可选)

## **1.17. Sync**

Sync State RPC API.

### **1.17.1. `sync_state_genSyncSpec`**

返回运行节点的 JSON 序列化链规范（即当前状态状态），具有同步状态。

### **1.17.1.1. Parameter**

### **1.17.1.2. Response**

- `MAP`
    - `"name"`: `STRING` - 链的名称。
    - `"id"`: `STRING` -  链ID
    - `"chainType"`: `STRING` - 链类型
    - `"bootNodes"`: `ARRAY` - 默认引导节点列表。
        - `STRING` - 引导节点multiaddress.
    - `"telemetryEndpoints"`: `ARRAY` - 默认终结点的列表。
        - `ARRAY`
            - `STRING` - 默认终结点的URL
            - `U32` - 最大详细程度。
    - `"protocolId"`: `STRING`协议Id.
    - `"properties"`: `MAP` - 一般属性。
        - `"ss58Format"`: `U32`
        - `"tokenDecimals"`: `U32`
        - `"tokenSymbol"`: `STRING`
    - `"forkBlocks"`: `ARRAY` - (可选)具有已知哈希值的块号。
        - `ARRAY`
            - `U32` - 区块数
            - `HASH` - 区块哈希
    - `"badBlocks"`: `ARRAY` - (可选) 已知的坏块哈希。
        - `HASH` - 区块哈希
    - `"consensusEngine"`: `NULL` -
    - `"genesis"`: `MAP`
        - `"raw"`: `MAP`
            - `"top"`: `MAP`
                - `HEX`: `HEX` - 键/值存储条目。
            - `"childrenDefault"`: `MAP`(可选)
                - `HEX`: `MAP` - 子存储键
                    - `HEX`: `HEX` - 键/值存储条目。
    - `"lightSyncState"`: `MAP` - (可选)
        - `"babeEpochChanges"`: `HEX` - 每个周期的 BABE 改变树。
        - `"babeFinalizedBlockWeight"`: `HEX` - 最终区块的 BABE 权重。
        - `"finalizedBlockHeader"`: `HEX` - 最佳最终区块的标头。
        - `"grandpaAuthoritySet"`: `HEX` -为 GRANDPA 设置的权限。

### **1.17.1.3. Example**

请求:

`curl -H "Content-Type: application/json" -d '{"id":1, "jsonrpc":"2.0", "method": "sync_state_genSyncSpec", "params":[true]}' http://localhost:9933`

返回:

`{
  "jsonrpc": "2.0",
  "result": {
    "badBlocks": null,
    "bootNodes": [
      "/dns/p2p.cc1-0.polkadot.network/tcp/30100/p2p/12D3KooWEdsXX9657ppNqqrRuaCHFvuNemasgU5msLDwSJ6WqsKc",
      "/dns/p2p.cc1-1.polkadot.network/tcp/30100/p2p/12D3KooWAtx477KzC8LwqLjWWUG6WF4Gqp2eNXmeqAG98ehAMWYH",
      "/dns/p2p.cc1-2.polkadot.network/tcp/30100/p2p/12D3KooWAGCCPZbr9UWGXPtBosTZo91Hb5M3hU8v6xbKgnC5LVao"
    ],
    "chainType": "Live",
    "consensusEngine": null,
    "forkBlocks": null,
    "genesis": {
      "raw": {
        "childrenDefault": {},
        "top": {
          "0x1a736d37504c2e3fb73dad160c55b2918ee7418a6531173d60d1f6a82d8f4d51000772c5f44ff1ae5233c073e4b0b85d7f070000": "0x66b1ebbaeb6b2beee0ef60ab899c6a6ccfc7e3cbf820e5be26f561b44a56832f00000000000000000000000000000000",
          "0x1a736d37504c2e3fb73dad160c55b2918ee7418a6531173d60d1f6a82d8f4d51009404c9922aa254ae3e28cda4d8d01efb050000": "0x7c3c0e9543220809e9207ece95c504006574f50c42361068e846dc51f7e44c7100000000000000000000000000000000",
          "0x1a736d37504c2e3fb73dad160c55b2918ee7418a6531173d60d1f6a82d8f4d5100abaa29210df0d8c56d796350a2d268cb060000": "0xfc5d04e7ff3965c8285a2c23aa573117deeed886bbe5e3be0974f1cf0a2ff21600000000000000000000000000000000"
        }
      }
    },
    "id": "polkadot",
    "lightSyncState": {
      "babeEpochChanges": "0x040911d09...000000002",
      "babeFinalizedBlockWeight": 652541,
      "finalizedBlockHeader": "0xdc1cfc709...6ad97958e",
      "grandpaAuthoritySet": "0xbd0331bba...ee7270000"
    },
    "name": "Polkadot",
    "properties": {
      "ss58Format": 0,
      "tokenDecimals": 10,
      "tokenSymbol": "DOT"
    },
    "protocolId": "dot",
    "telemetryEndpoints": [["/dns/telemetry.polkadot.io/tcp/443/x-parity-wss/%2Fsubmit%2F", 0]]
  },
  "id": 1
}`