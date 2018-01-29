## Điều kiện để nhận được Notification
### Notification tin tức chung
_App phải đăng ký device token, sử dụng api: register_device_token (Nếu người dùng đã đăng nhập thì truyền thêm user_id)_
### Notification tin tức về đội bóng, các trận đấu mà đội bóng tham gia:
_App phải follow team sử dụng api: device_follow_team_

**_Notification được push ở chế độ Data Notification, dữ liệu lấy ở phần data._**

### Match Notification
**Hiển thị**:
 _Title_: Tên trận đấu, ví dụ Manchester United - Everton. _Body_: Phụ thuộc vào subtype

|Type|SubType|Mô tả| Text body notification |
|----|------|------|---|
|**match_period**|start_1st|Hiệp 1 bắt đầu|Match started|
||start_2nd|Hiệp 2 bắt đầu|2nd half started: [body]|
||start_1aet|Hiệp phụ thứ 1 bắt đầu|1st extra time started: [body]|
||start_2aet|Hiệp phụ thứ 2 bắt đầu|2nd extra time started: [body]|
||halftime|Hiệp 1 kết thúc|Halftime finished: [body]|
||finish|Trận đấu kết thúc|Match finished: [body]
||other|Khác|[body]|
|**match_event**|goal|Bàn thắng|Goal: [body]|
||card|Thẻ phạt|Card: [body]|
||substitution|Thay người|Substitution: [body]|
||injury|Chấn thương|Injury: [body]|
||other|Khác|[body]|
|**match_announce**|reminder|Nhắc nhở thời gian trước trận đấu|Reminder: [body]|
||lineups|Đội hình ra sân|Lineups: [Body]|
||best_player|Cầu thủ xuất sắc nhất trận|Best player: [body]|
||other|Khác|[body]|
|**match_kickoff**|||[body]|
|**match_result**|||[body]|

[Title]: Lấy từ phần title của notification nhận được.

[body]: Lấy từ phần body của notification nhận được.

### Setting notification

|key|value|String VN|String ENG|
|---|---|---|---|
|news|0,1|Tin tức|News|
|start_match|0,1|Bắt đầu hiệp đấu|Start|
|reminder|0,1|Nhắc nhở trước trận đấu|Reminder|
|goal|0,1|Bàn thắng|Goals|
|card|0,1|Thẻ phạt|Cards|
|substitution|0,1|Thay người|Substitution|
|injury|0,1|Chấn thương|Injury|
|halftime|0,1|Kết thúc hiệp 1|Halftime|
|finish|0,1|Kết thúc trận đấu|Finish|
|lineups|0,1|Đội hình ra sân|Lineups|
|best_player|0,1|Cầu thủ xuất sắc nhất trận|Best player|
|language|0,1<br/>0: Tiếng Việt (`vi`)<br/>1: Tiếng Anh(`en`)<br/>Cài đặt để lấy tin tức và nhận tin nhắn theo ngôn ngữ|Ngôn ngữ|Language|

### Data Notification sample
_Nhắc nhở thời gian trước trận đấu_
`{sub_type=reminder, sofa_id=7663115, custom_data=[], object_id=1, app_id=1, object_type=match, body='30 min to start', type=match_announce, title='MU - Everton FA Cup'}`

_Đội hình ra sân_
`{sub_type=lineups, sofa_id=7663115, custom_data=[], object_id=1, app_id=1, object_type=match, body='Lineups', type=match_announce, title='MU - Everton FA Cup'}`

-----------
types: [
                    {id: 'match_kickoff', label: 'Kick-off'},
                    {id: 'match_result', label: 'Results'},
                    {id: 'match_announce', label: 'Match announcement'},
                    {id: 'match_period', label: 'Match Period'},
                    {id: 'match_event', label: 'Match Event'},
                ],
                subTypeItems: [
                    {parent_id: 'match_kickoff', id: "start_match", label: 'Trận đấu bắt đầu'},
                    {parent_id: 'match_kickoff', id: "start_match_2nd", label: 'Hiệp 2 bắt đầu'},
                    {parent_id: 'match_kickoff', id: "start_aet", label: 'Hiệp phụ'},
                    {parent_id: 'match_kickoff', id: "shootout", label: 'Luân lưu'},
                    {parent_id: 'match_result', id: "1st", label: 'Kết quả hiệp 1'},
                    {parent_id: 'match_result', id: "2nd", label: 'Kết quả hiệp 2'},
                    {parent_id: 'match_period', id: "start_1st", label: 'Hiệp 1 bắt đầu'},
                    {parent_id: 'match_period', id: "start_2nd", label: 'Hiệp 2 bắt đầu'},
                    {parent_id: 'match_period', id: "start_1aet", label: 'Hiệp phụ thứ nhất bắt đầu'},
                    {parent_id: 'match_period', id: "start_2aet", label: 'Hiệp phục thứ 2 bắt đầu'},
                    {parent_id: 'match_period', id: "halftime", label: 'Hiệp 1 kết thúc'},
                    {parent_id: 'match_period', id: "finish", label: 'Trận đấu kết thúc'},
                    {parent_id: 'match_period', id: "other", label: 'Khác'},
                    {parent_id: 'match_event', id: "goal", label: 'Bàn thắng'},
                    {parent_id: 'match_event', id: "card", label: 'Thẻ phạt'},
                    {parent_id: 'match_event', id: "substitution", label: 'Thay người'},
                    {parent_id: 'match_event', id: "injury", label: 'Trấn thương'},
                    {parent_id: 'match_event', id: "other", label: 'Khác'},
                    {parent_id: 'match_announce', id: "reminder", label: 'Nhắc nhở thời gian trước trận đấu'},
                    {parent_id: 'match_announce', id: "lineups", label: 'Đội hình'},
                    {parent_id: 'match_announce', id: "best_player", label: 'Cầu thủ xuất sắc trận'},
                    {parent_id: 'match_announce', id: "other", label: 'Khác'},
                ],

***
### Notification cho tin tức
Notification cho tin tức có dạng:

`{language=vi, object_id=1, object_type=app, is_active=0, source=Bongda24h, id=5, type=news, title=Trước vòng 19 Premier League: Đại chiến top 4, created_at=1513846051, featured_image=http://football.webvi.vn/assets/media/burnley-star-chris-wood-640486.jpg, layout_type=2}`

type: news: Notification cho Tin tức

id: ID chi tiết của tin tức

language: Ngôn ngữ (sau phục vụ cho việc setting ngôn ngữ hiển thị)

title: Title hiển thị lên notification

Khi click vào notification sẽ vào màn hình hiển thị chi tiết tin tức đó