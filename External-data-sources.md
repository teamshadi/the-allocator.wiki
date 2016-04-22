_The Allocator_ supports manual data entry and automatic data linking from external data sources in json format. This page lists the different sources and their detailed formats. All sources' endpoints are configurable from the `configSource`, a URL returning JSON of the following format, which itself is configurable in the _Back-End_ tab in _The Allocator_. By default, the app checks `/the-allocator-config.json` on the same server. This only works for locally installed versions, and not the githubpages version.

* [[External Accounts Data Source (EADS)]]
* [[EADS list of valid IDs]]
* [[External Prices Data Source (EPDS)]]
* [[Server version]]
* [[Excel export]]

`configSource` json format:

    {
      "riskThreshold": 0,
      "title1": "DIS Manager",
      "title2": "FFA Asset Management",
      "api": {
        "ServerVersion": "/ffa-dis-man/api/ServerVersion.php",
        "EADS": "/ffa-mfe/the-allocator-ffa/eads.php",
        "EadsName": "Marketflow",
        "EPDS": "/ffa-dis-man/api/fetchBbg.php",
        "EpdsName": "Bloomberg terminal",
        "excel": "/ffa-dis-man/api/export2excel.php",
        "RemoteDownload": "/ffa-dis-man/api/loadFromServer.php",
        "RemoteSave": "/ffa-dis-man/api/saveOnServer.php"
      }
    }
