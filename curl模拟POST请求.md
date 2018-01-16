curl模拟POST请求
```bash
$ curl -XPOST 10.16.111.168:17945/v1/parse_toml -d '{       "app": "tree",  "version": "1.6.0",     "operate": "offline",   "jid": "59676df58a3e2113a9b96358",      "tomlMD5": "76506215719ca    7789a62e891c714d802", }'
```