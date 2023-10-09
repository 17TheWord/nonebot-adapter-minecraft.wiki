# Player

| **字段名** | **数据类型** | **可能的值** | **说明**  |
| :--------: | :----------: | :----------: | :-------: |
|  nickname  |    String    |              | 玩家昵称  |
|    uuid    |    String    |              | 玩家 UUID |
| ipAddress  |    String    |              |  玩家 IP  |
|   level    |    String    |              | 玩家所在  |
|   speed    |    float     |              | 玩家速度  |

# 玩家聊天事件

| **字段名**  |   **数据类型**    |  **可能的值**   |       **说明**       |
| :---------: | :---------------: | :-------------: | :------------------: |
| server_name |      String       |                 | 收到事件的服务器名称 |
|  post_type  |      String       |     message     |       上报类型       |
|  sub_type   |      String       |      chat       |        子类型        |
| event_name  |      String       | ServerChatEvent |       事件名称       |
|   player    | [Player](#player) |                 |    发送消息的玩家    |
|   message   |      Message      |                 |      发送的消息      |


# 玩家加入事件

| **字段名**  |   **数据类型**    |       **可能的值**       |       **说明**       |
| :---------: | :---------------: | :----------------------: | :------------------: |
| server_name |      String       |                          | 收到事件的服务器名称 |
|  post_type  |      String       |          notice          |       上报类型       |
|  sub_type   |      String       |           join           |        子类型        |
| event_name  |      String       | ForgePlayerLoggedInEvent |       事件名称       |
|   player    | [Player](#player) |                          |      加入的玩家      |

# 玩家离开事件

| **字段名**  |   **数据类型**    |       **可能的值**        |       **说明**       |
| :---------: | :---------------: | :-----------------------: | :------------------: |
| server_name |      String       |                           | 收到事件的服务器名称 |
|  post_type  |      String       |          notice           |       上报类型       |
|  sub_type   |      String       |           quit            |        子类型        |
| event_name  |      String       | ForgePlayerLoggedOutEvent |       事件名称       |
|   player    | [Player](#player) |                           |      离开的玩家      |

# 玩家重生事件

| **字段名**  |   **数据类型**    |      **可能的值**       |       **说明**       |
| :---------: | :---------------: | :---------------------: | :------------------: |
| server_name |      String       |                         | 收到事件的服务器名称 |
|  post_type  |      String       |         notice          |       上报类型       |
|  sub_type   |      String       |          death          |        子类型        |
| event_name  |      String       | ForgePlayerRespawnEvent |       事件名称       |
|   player    | [Player](#player) |                         |      重生的玩家      |
