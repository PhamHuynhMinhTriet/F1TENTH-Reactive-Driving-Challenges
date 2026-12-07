# F1TENTH Gym: one ego car + three autonomous opponents
bridge:
  ros__parameters:
    ego_namespace: 'ego_racecar'
    ego_scan_topic: 'scan'
    ego_odom_topic: 'odom'
    ego_drive_topic: 'drive'

    scan_distance_to_base_link: 0.0
    scan_fov: 4.7
    scan_beams: 1080

    map_path: '/home/adminadmin/F1Tenth-Repository/src/f1tenth_gym_ros/maps/Catalunya_map_new'
    map_img_ext: '.png'

    num_agent: 4

    sx: 0.0
    sy: 0.0
    stheta: 0.9894

    waypoint_csv: '/home/adminadmin/F1Tenth-Repository/src/waypoints/catalunya_path.csv'
    opponent_namespaces: ['opp_racecar', 'opp2_racecar', 'opp3_racecar']
    opponent_scan_topics: ['opp_scan', 'opp2_scan', 'opp3_scan']
    opponent_start_indices: [144, 294, 444]
    opponent_speed: 5.0
    pure_pursuit_lookahead: 1.5
    wheelbase: 0.3302
    max_steer: 0.4189

    kb_teleop: false
