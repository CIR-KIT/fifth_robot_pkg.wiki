# メモ

***

## Gazebo構築について

足回りの稼働にLRFの点灯まで. これに使ったのは 3f4a85b までで `fifth_robot_description` の 各要素のみ.

詳細には,

`fifth_robot_gazebo.launch` から実行.

`robot_description` について ファイル `fifth_robot.urdf` より `xacro` 経由で読み込んで param `robot_description` へアップ
`urdf_spawner` について param `robot_description` より urdf を読み込んで fifth_robot の urdf を gazeboへ召喚

`controller_manager` について `fifth_robot` ns に `joint_state_controller` および `diff_drive_controller` をロードし
`robot_state_publisher` が `fifth_robot` ns の poseだの何だのを管理.

おまけで `rqt_steering` つき.


## Static TF Publisher

Fixed Frame [map] does not exist とか言われるので構築中. どうしよう