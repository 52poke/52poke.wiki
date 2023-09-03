A example of `mediawiki.revision-create` event:

```json
{ 
  "$schema": "/mediawiki/revision/create/1.1.0",
  "database": "52poke_wiki",
  "meta": {
    "domain": "wiki.52poke.com",
    "dt": "2023-09-03T05:34:20Z",
    "id": "ab029e73-7aaa-4da3-aa16-f2c7aa62474a",
    "request_id": "f67185e43c190e502af954e7",
    "stream": "mediawiki.revision-create",
    "uri": "https://wiki.52poke.com/wiki/%E7%A5%9E%E5%A5%87%E5%AE%9D%E8%B4%9D%E7%99%BE%E7%A7%91:%E6%B2%99%E7%9B%92"
  },
  "page_id": 1877,
  "page_is_redirect": false,
  "page_namespace": 4,
  "page_title": "神奇宝贝百科:沙盒",
  "performer": {
    "user_edit_count": 18074,
    "user_groups": [
      "bureaucrat",
      "sysop",
      "*",
      "user",
      "autoconfirmed"
    ],
    "user_id": 2,
    "user_is_bot": false,
    "user_registration_dt": "2010-08-20T14:55:47Z",
    "user_text": "Mudkip"
  },
  "rev_content_changed": true,
  "rev_content_format": "text/x-wiki",
  "rev_content_model": "wikitext",
  "rev_id": 2228591,
  "rev_len": 1290,
  "rev_minor_edit": false,
  "rev_parent_id": 2228590,
  "rev_sha1": "svtjxk0e8d0aw6tagrfxw2i2bczbqbo",
  "rev_slots": {
    "main": {
      "rev_slot_content_model": "wikitext",
      "rev_slot_origin_rev_id": 2228591,
      "rev_slot_sha1": "svtjxk0e8d0aw6tagrfxw2i2bczbqbo",
      "rev_slot_size": 1290
  "rev_minor_edit": false,
  "rev_parent_id": 2228590,
  "rev_sha1": "svtjxk0e8d0aw6tagrfxw2i2bczbqbo",
  "rev_slots": {
    "main": {
      "rev_slot_content_model": "wikitext",
      "rev_slot_origin_rev_id": 2228591,
      "rev_slot_sha1": "svtjxk0e8d0aw6tagrfxw2i2bczbqbo",
      "rev_slot_size": 1290
    }
  },
  "rev_timestamp": "2023-09-03T05:34:20Z"
}
```