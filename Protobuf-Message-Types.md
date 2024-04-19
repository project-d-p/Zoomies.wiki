```.proto
message Vec3 {
    double x = 1;
    double y = 2;
    double z = 3;
}

enum State {
    STATE_UNSPECIFIED = 0;
    STATE_STAND = 1;
    STATE_RUN = 2;
    STATE_SIT = 3;
}

// client->server
message Movement {
    string player_id = 1; // 플레이어의 id
    Vec3 orientation = 2; // 플레이어의 바라보는 방향
    Vec3 progess_vector = 3; // 플레이어의 진행 방향
    State state = 4;
    string timestamp = 5;
}

// server->client
message PlayerPosition {
    string player_id = 1;
    Vec3 position = 2;
    Vec3 orientation = 3;
    State state = 4;
    string timestamp = 5;
}

message Message {
    oneof message_type {
	Movement movement = 1;
	PlayerPosition player_position = 2;
    }
}
```