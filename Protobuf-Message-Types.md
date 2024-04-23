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

syntax = "proto3";

package matching;

service MatchingService {
  rpc create_channel(Empty) returns (room_response);
  rpc attach_player(request_launch) returns (response_launch)
}

message Empty {
}

message room_response {
  $tring channel_id = 1;
  string udp_ip = 2;
  string udp_port = 3; 
  string tcp_ip = 4;
  string tcp_port = 5; 
}

message request_launch {
  repeated string player_token = 1;
  string channel_id = 2;
}

message response_launch {
  int32 status = 1;
}


```