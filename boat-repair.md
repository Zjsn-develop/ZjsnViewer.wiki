Request
```
GET http://s2.jr.moefantasy.com/boat/repair/433/2/&t=1466209196089&e=34d4d450090b72af921c361c0f3300f6&gz=1&market=2&channel=0&version=2.4.0 HTTP/1.1
Accept-Encoding: identity
Cookie: aliyungf_tc=AQAAADzyK1272AYANGLc3TGBMcWwNeYN;  HttpOnly;hf_skey=3242198.3242198..1466207821.1.c9b480101f6bf3fde5e3f8cf21065164; path=/;QCLOUD=a
User-Agent: Dalvik/1.6.0 (Linux; U; Android 4.2.2; GT-P5210 Build/JDQ39E)
Host: s2.jr.moefantasy.com
Connection: Keep-Alive

```

Response headers
```

HTTP/1.1 200 OK
Date: Sat, 18 Jun 2016 00:19:56 GMT
Content-Type: application/octet-stream
Connection: keep-alive
Cache-Control: max-age=2592000
Set-Cookie: qcloud=4e41fe09bebc147635dfa4022b09ebe1
Content-Length: 728

```
Response body

```JSON
{
    "repairDockVo": [
        {
            "locked": 0,
            "id": 1,
            "startTime": 1466209194,
            "shipId": "285",
            "endTime": 1466215641
        },
        {
            "locked": 0,
            "id": 2,
            "startTime": 1466209196,
            "shipId": "433",
            "endTime": 1466210160
        },
        {
            "locked": 0,
            "id": 3,
            "startTime": 1466207990,
            "shipId": "574",
            "endTime": 1466209787
        },
        {
            "locked": 0,
            "id": 4,
            "startTime": 1466208303,
            "shipId": "203",
            "endTime": 1466215567
        }
    ],
    "updateTaskVo": [
        {
            "condition": [
                {
                    "eventNeed": [],
                    "finishedAmount": 2,
                    "totalAmount": 5,
                    "targetCid": 0,
                    "actionType": 11
                }
            ],
            "taskCid": 5200132
        }
    ],
    "userVo": {
        "steel": 87562,
        "oil": 27108,
        "aluminium": 14952,
        "ammo": 21489,
        "gold": 2140
    },
    "shipVO": {
        "create_time": "1463028348",
        "equipment0": [
            "10005121",
            "10008421",
            "10008621"
        ],
        "exp": 557,
        "fleetId": 1,
        "loveMax": 100,
        "equipment2": [
            -1,
            -1,
            -1
        ],
        "use_equipment": 0,
        "uid": 3242198,
        "skin_cid": "0",
        "battleProps": {
            "speed": "38",
            "oil": 15,
            "hit_repair": 0,
            "aluminium": 0,
            "miss": 95,
            "crit_repair": 0,
            "miss_repair": 0,
            "luck": 15,
            "range": 1,
            "antisub": 63,
            "airDef": 58,
            "hp": 27,
            "atk": 40,
            "radar": 30,
            "def": 38,
            "torpedo": 98,
            "hit": 86,
            "ammo": 20
        },
        "id": 433,
        "equipment": [
            "10009121",
            "10015521",
            "10015821"
        ],
        "equipment1": [
            "10009121",
            "10015821",
            "10015821"
        ],
        "capacitySlotMax": [
            0,
            0,
            0,
            0
        ],
        "sink_num": 0,
        "nextSkillId": "72",
        "equipmentArr": [
            "10009121",
            "10015521",
            "10015821"
        ],
        "nextExp": 57200,
        "battlePropsMax": {
            "hit": 88,
            "oil": 15,
            "aluminium": 0,
            "air_def": 17,
            "miss": 95,
            "luck": 15,
            "torpedo": 98,
            "antisub": 65,
            "hp": 30,
            "atk": 40,
            "radar": 32,
            "def": 38,
            "ammo": 20
        },
        "skillType": "7",
        "capacitySlot": [
            0,
            0,
            0,
            0
        ],
        "strengthenAttribute": {
            "def": 300,
            "atk": 300,
            "air_def": 360,
            "torpedo": 660
        },
        "level": 96,
        "shipCid": 11006811,
        "love": 100,
        "isLocked": 1,
        "energy": 10,
        "skillLevel": 1,
        "capacitySlotExist": [
            2,
            2,
            2,
            0
        ],
        "battlePropsBasic": {
            "speed": "38",
            "oil": 15,
            "hit_repair": 0,
            "aluminium": 0,
            "miss": 90,
            "crit_repair": 0,
            "miss_repair": 0,
            "luck": 12,
            "range": 1,
            "antisub": 63,
            "airDef": 47,
            "hp": 30,
            "atk": 37,
            "radar": 30,
            "def": 38,
            "torpedo": 91,
            "hit": 85,
            "ammo": 20
        },
        "skillId": "71",
        "married": 0,
        "status": 2
    },
    "status": 1
}
```
