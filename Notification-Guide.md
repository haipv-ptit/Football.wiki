## I. Topic
|Chức năng|Cấu trúc|Mô tả|
|---|---|---|
|Tin tức của ứng dụng|`news_app_{appId}`|`appId`: Id của ứng dụng|
|Tin tức của đội bóng|`news_team_{teamId}`|`teamId`: Id của đội bóng|
|Tin tức của trận đấu|`news_match_{matchId}`|`matchId`: Id của trận đấu|
|Ngôn ngữ|`language_{languageCode}`|`languageCode`: Mã ngôn ngữ `vi`, `en`|
|Theo dõi trận đấu|`event_match_{matchId}`|`matchId`: Id trận đấu|
|Sự kiện liên quan đến trận đấu|`event_type_{footballEventType}`|**footballEventType**:<br/>`football_goal`: Bàn thắng<br/>`football_card`: Thẻ phạt<br/>`football_lineups`: Đội hình<br/>`football_substitution`: Thay người<br/>`football_start`: Bắt đầu<br/>`football_finish`: Kết thúc<br/>`football_reminder`: Nhắc nhở trước trận đấu<br/>`football_other`: Các sự kiện khác|
## II. Send Topic from Server:
|Chức năng|Cấu trúc|Mô tả|
|---|---|---|
|Tin tức của ứng dụng theo ngôn ngữ|`news_app_{appId} && language_{languageCode}`|`appId`: Id của ứng dụng, `languageCode`: Ngôn ngữ của tin tức|
|Tin tức của đội bóng theo ngôn ngữ|`news_team_{teamId} && language_{languageCode}`|`teamId`: Id của đội bóng, `languageCode`: Ngôn ngữ của tin tức|
|Tin tức của trận đấu theo ngôn ngữ|`news_match_{matchId} && language_{languageCode}`|`matchId`: Id của trận đấu, `languageCode`: Ngôn ngữ của tin tức|
|Sự kiện liên quan đến trận đấu|`event_match_{matchId} && event_type_{footballEventType}`|`matchId`: Id trận đấu, `footballEventType`: Mã loại sự kiện|
## III. Format message from Server:
|Chức năng|Notification|Data|
|---|---|---|
|Tin tức|`title`: Để trống<br/>`body`: Trường `title` của Tin tức<br/>`tag`: `news_{newsId}`|`id`: Id của tin tức<br/>`title`: Title của tin tức<br/>`type: news`<br/>`language`: Ngôn ngữ của tin tức|
|Trận đấu|`title`: Home team vs Away team<br/>`body`: Body text<br/>`tag`: `match_{matchId}`|`id`: Id trận đấu<br/>`sofa_id`: Id sofa của trận đấu<br/>`type: match`<br/>`title`: Home team vs Away team<br/>`body`: body text<br/>`sub_type`: Football event type|