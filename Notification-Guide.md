## I. Topic
|Chức năng|Cấu trúc|Mô tả|
|---|---|---|
|Tin tức của ứng dụng|`news_app_{appId}`|`appId`: Id của ứng dụng|
|Tin tức của đội bóng|`news_team_{teamId}`|`teamId`: Id của đội bóng|
|Tin tức của trận đấu|`news_match_{matchId}`|`matchId`: Id của trận đấu|
|Ngôn ngữ|`language_{languageCode}`|`languageCode`: Mã ngôn ngữ `vi`, `en`|
|Theo dõi trận đấu|`event_match_{matchId}`|`matchId`: Id trận đấu|
|Theo dõi trận đấu theo team|`event_match_team_{teamId}`|`teamId`: Id của đội bóng|
|Sự kiện liên quan đến trận đấu|`event_type_{footballEventType}`|**footballEventType**:<br/>`football_goal`: Bàn thắng<br/>`football_card`: Thẻ phạt<br/>`football_lineups`: Đội hình<br/>`football_substitution`: Thay người<br/>`football_start`: Bắt đầu<br/>`football_finish`: Kết thúc<br/>`football_reminder`: Nhắc nhở trước trận đấu<br/>`football_other`: Các sự kiện khác|
## II. Send Topic from Server:
|Chức năng|Cấu trúc|Mô tả|
|---|---|---|
|Tin tức của ứng dụng theo ngôn ngữ|`news_app_{appId} && language_{languageCode}`|`appId`: Id của ứng dụng, `languageCode`: Ngôn ngữ của tin tức|
|Tin tức của đội bóng theo ngôn ngữ|`news_team_{teamId} && language_{languageCode}`|`teamId`: Id của đội bóng, `languageCode`: Ngôn ngữ của tin tức|
|Tin tức của trận đấu theo ngôn ngữ|`news_match_{matchId} && language_{languageCode}`|`matchId`: Id của trận đấu, `languageCode`: Ngôn ngữ của tin tức|
|Sự kiện liên quan đến trận đấu|`(event_match_{matchId} \|\| event_match_team_{homeTeamId} \|\| event_match_team_{awayTeamId}) && event_type_{footballEventType}`|`matchId`: Id trận đấu, `footballEventType`: Mã loại sự kiện, `homeTeamId`: Id đội chủ nhà, `awayTeamId`: Id đội khách|
## III. Format message from Server:
|Chức năng|Notification|Data|
|---|---|---|
|Tin tức|`title`: Để trống<br/>`body`: Trường `title` của Tin tức<br/>`tag`: `news_{newsId}`|`id`: Id của tin tức<br/>`title`: Title của tin tức<br/>`type: news`<br/>`language`: Ngôn ngữ của tin tức<br/>`news_type`: news  hay video<br/>`object_type`, `object_id`: objectType, objectId của tin tức|
|Trận đấu|`title`: Home team vs Away team<br/>`body`: Body text<br/>`tag`: `match_{matchId}`|`id`: Id trận đấu<br/>`sofa_id`: Id sofa của trận đấu<br/>`type: match`<br/>`title`: Home team vs Away team<br/>`body`: body text<br/>`sub_type`: Football event type|
## IV. Đăng ký, hủy đăng ký nhận tin ở Client
Client app (iOs, Android) đăng ký/ hủy đăng ký nhận tin thông qua subcrible/unsubrible Topic<br/>
Xử lý cả 2 trường hợp Notification Message và Data Message

|Chức năng|Cấu trúc|Mô tả|Ghi chú|
|---|---|---|---|
|Tin tức của ứng dụng|`news_app_{appId}`|`appId`: Id của ứng dụng||
|Tin tức của đội bóng|`news_team_{teamId}`|`teamId`: Id của đội bóng||
|Tin tức của trận đấu|`news_match_{matchId}`|`matchId`: Id của trận đấu|Mỗi khi ứng dụng mở, lấy tất cả các trận đấu của team, trận đấu nào chưa đăng ký theo dõi => đăng ký theo dõi trận đấu đó|
|Ngôn ngữ|`language_{languageCode}`|`languageCode`: Mã ngôn ngữ `vi`, `en`|Khi thay đổi ngôn ngữ, hủy đăng ký ngôn ngữ cũ và đăng ký ngôn ngữ mới|
|Theo dõi trận đấu|`event_match_{matchId}`|`matchId`: Id trận đấu|
|Theo dõi trận đấu theo team|`event_match_team_{teamId}`|`teamId`: Id của đội bóng|
|Sự kiện liên quan đến trận đấu|`event_type_{footballEventType}`|**footballEventType**:<br/>`football_goal`: Bàn thắng<br/>`football_card`: Thẻ phạt<br/>`football_lineups`: Đội hình<br/>`football_substitution`: Thay người<br/>`football_start`: Bắt đầu<br/>`football_finish`: Kết thúc<br/>`football_reminder`: Nhắc nhở trước trận đấu<br/>`football_other`: Các sự kiện khác|Mặc định ban đầu các sự kiện đều được đăng ký hết. Người dùng có thể đăng ký/ hủy đăng ký thông qua màn hình setting tin nhắn|