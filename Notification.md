### Match Notification
|Type|SubType|Mô tả|
|----|------|------|
|**match_period**|start_1st|Hiệp 1 bắt đầu|
||start_2nd|Hiệp 2 bắt đầu|
||start_1aet|Hiệp phụ thứ 1 bắt đầu|
||start_2aet|Hiệp phụ thứ 2 bắt đầu|
||halftime|Hiệp 1 kết thúc|
||finish|Trận đấu kết thúc|
||other|Khác|
|**match_event**|goal|Bàn thắng|
||card|Thẻ phạt|
||substitution|Thay người|
||injury|Chấn thương|
||other|Khác|
|**match_announce**|reminder|Nhắc nhở thời gian trước trận đấu|
||lineups|Đội hình ra sân|
||best_player|Cầu thủ xuất sắc nhất trận|
||other|Khác|
### Data Notification sample
_Nhắc nhở thời gian trước trận đấu_
`{sub_type=reminder, sofa_id=7663115, custom_data=[], object_id=1, app_id=1, object_type=match, body='30 min to start', type=match_announce, title='MU - Everton FA Cup'}`

_Đội hình ra sân_
`{sub_type=lineups, sofa_id=7663115, custom_data=[], object_id=1, app_id=1, object_type=match, body='Lineups', type=match_announce, title='MU - Everton FA Cup'}`