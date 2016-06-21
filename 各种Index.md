|Key|Type|Explain|Index|
|-----|:----|:----|:----:|
|nodeRounter.condition.weight|INT|随机概率|50|
|nodeRounter.condition.type|INT|带路条件类型|0:无条件靠脸<br>1：总等级≥num<br>2：总等级≤num<br>3：舰娘数≥num<br>4：舰娘数≤num<br>5：shipType数量≥num<br>6：shipType数量≤num<br>11：旗舰为shipType<br>14：总索敌≥num<br>15：旗舰航速≥num<br>16：旗舰航速≤num<br>17：最低航速≥num<br>18：最低航速≤num<br>19：最高航速≥num<br>20：最高航速≤num<br>21：平均航速≥num|
|nodeRounter.condition.shipType|INT|需求类型|1:航母<br>2：轻母<br>3：水母<br>4：战列<br>5：航战<br>6：战巡<br>7：重巡<br>8：航巡<br>9：雷巡<br>10：轻巡<br>11：重炮<br>12:驱逐<br>13：潜母<br>14：潜艇<br>15：炮艇<br>16：补给<br>17：其他|
|nodeRounter.condition.go|INT|判定顺序|先判定go为1的条件<br>再判定go为0的|
------

|Key|Type|Explain|Index|
|-----|:----|:----|:----:|
|dismantle|INT|资源代码|2：油<br>3：弹<br>4：钢<br>9：铝|

|Index|Country|CN|
|-----|:----|:---:|
|1|J|日本|
|2|G|德国|
|3|E|英国|
|4|U|美国|
|5|I|意大利|
|6|F|法国|
|7|S|苏联|
|8|C|中国|
|9|N/A|其他|