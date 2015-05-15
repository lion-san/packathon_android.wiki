https://URL/apiv0/dp/data/master/${マスタテーブル名}
リーグマスタ：league_master
選手マスタ：player_master
簡易ポジションコード：simple_player_code
チームマスタ：team_master
球場マスタ：stadium_master
打者結果：batter_result
打者結果カテゴリ：batter_result_category
打者イベント：batter_event
打者イベントカテゴリ：batter_event_category
打球方向：ball_position
走者イベント：runner_event
球種マスタ：type_pitch_master
補足情報マスタ：additional_information_master
守備イベント：defence_event
守備隊形マスタ：defence_formation_master
作戦マスタ：operation_master
審判マスタ：umpire_master
天候マスタ：weather_master

===================================================================

https://URL/apiv0/dp/data/record/${イベント情報テーブル名}
イベント情報：event_info
試合日程：game_schedule
試合情報：game_info
イニング情報：inning_info
シーズン打者成績：season_batter_record
シーズン投手成績：season_pitcher_record
シーズン対戦成績：season_competition_record
チーム成績：team_record
チーム対戦成績：team_vs_record


===================================================================
https://URL/apiv0/dp/data/pitchsearch?
pretty&count" -XPOST -H "Content-Type:application/json" -d '
{
"date": "2015/04/02",
"primary": {
"kind": "batter",
"team_code": "2008001",
"player_code": "2002059"
},
"target": {
"team_code": "2005003",
"player_code": "2014059",
"lr": "L"
},
"filter": {
"batter_result_code" : "BALL",
"batter_result_category" : "2",
"batter_event_code" : "BB",
"batter_event_category" : "5",
"batter_event_detail" : "1",
"pitch_type": "straight",
"course" : 22,
"count": {
"balls" : 4,
"strikes" : 1,
"outs" : 1
},
"runner": {
"first_runner":true,
"second_runner":true,
"third_runner":false
}
}
}
'