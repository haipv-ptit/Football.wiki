## I. Topic
|Chức năng|Cấu trúc|Mô tả|
|---|---|---|
|Tin tức của ứng dụng|`news_app_{appId}`|`appId`: Id của ứng dụng|
|Tin tức của đội bóng|`news_team_{teamId}`|`teamId`: Id của đội bóng|
|Tin tức của trận đấu|`news_match_{matchId}`|`matchId`: Id của trận đấu|
|Ngôn ngữ|`language_{languageCode}`|`languageCode`: Mã ngôn ngữ `vi`, `en`|
|Sự kiện liên quan đến trận đấu|`event_match_{matchId}`|`matchId`: Id trận đấu|
## II. Send Topic from Server:
|Chức năng|Cấu trúc|Mô tả|
|---|---|---|
|Tin tức của ứng dụng theo ngôn ngữ|`news_app_{appId} && language_{languageCode}`|`appId`: Id của ứng dụng, `languageCode`: Ngôn ngữ của tin tức|
|Tin tức của đội bóng theo ngôn ngữ|`news_team_{teamId} && language_{languageCode}`|`teamId`: Id của đội bóng, `languageCode`: Ngôn ngữ của tin tức|
|Tin tức của trận đấu theo ngôn ngữ|`news_match_{matchId} && language_{languageCode}`|`matchId`: Id của trận đấu, `languageCode`: Ngôn ngữ của tin tức|
|Sự kiện liên quan đến trận đấu|`event_match_{matchId}`|`matchId`: Id trận đấu|